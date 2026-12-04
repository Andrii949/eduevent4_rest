# EduEvent: moduł 4. Zapisy i lista rezerwowa

Wersja 0.3, 15.11.2026. Plan implementacji z integracją REST/HTTP.

**Status: projekt rozwiązania, a nie potwierdzenie gotowej implementacji.**
Nazwy endpointów między modułami, sposób uwierzytelniania usług i kontrakt ACK wymagają uzgodnienia z zespołem. Dokument podaje kompletny proponowany kontrakt.

## 1. Cel i zakres

Moduł przydziela miejsca na wydarzenia, prowadzi kolejkę rezerwową, obsługuje rezygnacje i automatyczny awans. PostgreSQL przechowuje rozstrzygnięcie. Odpowiedź API po COMMIT jest wiążąca, niezależnie od dostępności modułu powiadomień.

Funkcje podstawowe:

1. Zapis użytkownika i wybór statusu CONFIRMED albo WAITLISTED.
2. Odrzucenie drugiego aktywnego zapisu na to samo wydarzenie.
3. Rezygnacja i promocja pierwszej oczekującej osoby w jednej transakcji.
4. Lista uczestników, lista rezerwowa, pozycja i historia zapisów.
5. Zmiana limitu, limit kolejki i okna czasowe zapisów/rezygnacji.
6. Ręczne dodanie/usunięcie przez organizatora z audytem.
7. Anulowanie zapisów po odwołaniu wydarzenia.
8. Trwała historia statusów i dostarczenie zdarzeń do modułu 7 przez REST.

Poza zakresem: tworzenie kont, pełny katalog wydarzeń, wysyłanie e-maili, obecność, raporty, rekomendacje i frontend całego EduEvent. Swagger oraz niewielki ekran demonstracyjny wystarczą do samodzielnego pokazania modułu. Ostateczny interfejs integrujemy z zespołem.

## 2. Zmiana transportu

Kafka i jej konfiguracja znikają. Zostają tabela outbox, worker i komunikaty domenowe. Adapter `RestNotificationPublisher` korzysta z HTTPX zamiast producenta brokera.

```text
Użytkownik -> API modułu 4 -> PostgreSQL: zapis + historia + outbox
                         <- 201 po COMMIT

Worker -> PostgreSQL: odczyt oczekujących komunikatów
Worker -> REST modułu 7: POST /internal/v1/enrollment-events
       <- trwałe potwierdzenie przyjęcia
Worker -> PostgreSQL: delivered_at
```

REST jest transportem żądanie–odpowiedź. Asynchroniczność względem użytkownika zapewnia osobny worker i trwały outbox. Bezpośrednie wywołanie modułu 7 w transakcji zapisu wydłużałoby blokadę i uzależniało rejestrację od jego dostępności.

W MVP jest jeden odbiorca push: moduł 7. Raporty i obecność pobierają dane przez GET. Jeśli później dojdzie kolejny odbiorca push, dodajemy osobne rekordy dostarczenia dla każdego odbiorcy. Jedno globalne `delivered_at` nie wystarczy do śledzenia kilku usług.

## 3. Granice i integracja zespołowa

| Moduł | Właściciel danych | Współpraca z modułem 4 |
|---|---|---|
| 1. Konta | tożsamość, role, klucze JWT | M4 weryfikuje podpis, issuer, audience i ważność tokena |
| 2. Wydarzenia | event_id, opis, organizator, termin i zatwierdzona konfiguracja wydarzenia | przekazuje wersjonowaną konfigurację puli do M4 |
| 4. Zapisy | pule miejsc, statusy zapisów, kolejka, historia | jedyny moduł podejmujący decyzję o przydziale miejsca |
| 6. Obecność | potwierdzenie obecności | odczytuje uprawnioną listę uczestników z M4 |
| 7. Powiadomienia | trwały inbox i dalsza wysyłka | przyjmuje zdarzenia z workera po REST |
| 8. Raporty | obliczenia raportów | odczytuje stronicowane dane M4 lub uzgodnione agregaty |

Moduły nie zapisują bezpośrednio do tabel M4. M4 nie tworzy drugiego niezależnego katalogu wydarzeń. `seat_pools` jest lokalną projekcją danych potrzebnych do zapisów.

**Synchronizacja M2–M4:** M2 wysyła pełną konfigurację z `source_version` do `PUT /internal/v1/events/{event_id}/seat-pool`. M4 pod blokadą przyjmuje nowszą wersję, identyczne powtórzenie zwraca 200, starszą lub sprzeczną wersję odrzuca jako 409. Błędny limit poniżej liczby potwierdzonych osób zwraca 409. Przy zwiększeniu limitu M4 od razu promuje oczekujących.

Przy timeout M2 pokazuje stan `PENDING_SYNC`, ponawia identyczną wersję i nie informuje o zakończeniu operacji przed ACK z M4. W szczególności odwołanie wydarzenia jest zakończone dopiero po anulowaniu zapisów w M4. M2 musi trwale zachować zadanie synchronizacji, np. we własnym outboxie. Nie istnieje wspólna transakcja obu modułów. Do chwili zastosowania konfiguracji M4 działa na ostatniej zatwierdzonej wersji. To ograniczenie trzeba uwzględnić w interfejsie i demonstracji.

Samodzielny tryb deweloperski zastępuje M1/M2 i M7 stubami. JWT oraz `X-User-Id` to osobne tryby. Nagłówek testowy wolno włączyć tylko jawną konfiguracją development, nigdy jako awaryjny sposób logowania w produkcji.

## 4. Stos i uruchamianie

| Element | Rola | Etap |
|---|---|---|
| Python, FastAPI, Pydantic | REST API, walidacja, OpenAPI | MVP |
| SQLAlchemy 2, Alembic | mapowanie, transakcje i migracje | MVP |
| PostgreSQL | dane, blokady, outbox, idempotencja | MVP |
| HTTPX | połączenia workera z modułem 7 | MVP integracji |
| pytest + prawdziwy PostgreSQL | testy logiki, integracji i współbieżności | od początku |
| Docker Compose | API, baza, worker, stub odbiorcy | MVP |
| Redis | opcjonalny cache dostępności i rate limit | po poprawnym MVP |
| nginx + repliki API | opcjonalny reverse proxy i test odporności | rozszerzenie |

Podstawowe uruchomienie: jedna kopia API, PostgreSQL i osobny worker. W lokalnym demo także stub modułu 7. API i worker używają tego samego obrazu oraz osobnych komend startowych. Readiness sprawdza bazę. Awaria odbiorcy nie zmienia readiness API zapisów.

W produkcji HTTPS, sekrety ze środowiska i kontrola dostępu do endpointów wewnętrznych. W sieci Compose HTTP może służyć do demonstracji. Sam prefiks `/internal` nie zabezpiecza endpointu.

## 5. Reguły biznesowe

- Pula musi być OPEN, a `now` należeć do przedziału `[registration_opens_at, registration_closes_at)`. Czas UTC, timezone-aware. Gdy brak końca, obowiązuje `starts_at`.
- Jeden użytkownik ma najwyżej jeden aktywny zapis na wydarzenie.
- Nowa osoba dostaje miejsce tylko przy wolnej pojemności i pustej kolejce.
- Kolejkę porządkuje `enrollment.id`, przydzielane przy flush po uzyskaniu blokady puli. To kolejność przyjęcia w transakcji, nie gwarantowana kolejność kliknięć w przeglądarce.
- CONFIRMED lub WAITLISTED może przejść do CANCELLED. WAITLISTED może awansować do CONFIRMED.
- CANCELLED jest stanem końcowym. Powrót tworzy nowy rekord na końcu kolejki.
- Uczestnik rezygnuje przed `cancellation_closes_at`, domyślnie `starts_at`. Organizator usuwa uczestnika przed rozpoczęciem wydarzenia. Uzgadniamy równość granic jako odmowę.
- Zmniejszenie capacity poniżej confirmed_count lub waitlist_limit poniżej aktualnej kolejki jest niedozwolone.
- Zwiększenie capacity i anulowanie potwierdzonego zapisu wywołuje promocję w tej samej transakcji.
- Odwołanie wydarzenia zamyka pulę, anuluje wszystkie aktywne zapisy i tworzy historię oraz komunikaty anulowania.
- Powtórna anulacja już anulowanego zapisu zwraca jego aktualny stan, bez drugiej promocji, historii ani zdarzenia.

Inwarianty po każdej zatwierdzonej zmianie:

1. `0 <= confirmed_count <= capacity`.
2. `waitlisted_count >= 0`, a jeśli limit istnieje, licznik go nie przekracza.
3. Przy OPEN i nieodwołanej puli: nie pozostawiamy wolnych miejsc, gdy ktoś czeka. Po odwołaniu obie listy mają licznik 0.
4. Liczniki odpowiadają liczbie rzeczywistych aktywnych rekordów.

CHECK chroni wartości w wierszu puli, a nie rzeczywistą liczbę rekordów w innej tabeli. Spójność liczników zapewnia procedura transakcyjna, testy oraz kontrola okresowa.

## 6. Model danych

| Tabela | Najważniejsze pola |
|---|---|
| seat_pools | event_id PK, organizer_id, title, starts_at, status, capacity, waitlist_limit, confirmed_count, waitlisted_count, registration_opens_at, registration_closes_at, cancellation_closes_at, source_version, event_sequence |
| enrollments | id PK, event_id FK, user_id, status, source, created_at, confirmed_at, cancelled_at, cancel_reason |
| enrollment_history | id PK, enrollment_id FK, previous_status, new_status, actor_id, reason, occurred_at |
| idempotency_requests | actor_id, method, canonical_path, key, request_hash, response_status, response_body, response_headers, expires_at |
| outbox_messages | message_id UUID PK, event_id, event_sequence, schema_version, event_type, payload, occurred_at, attempts, next_attempt_at, delivered_at, delivery_status, last_error |

Klucz idempotencji: UNIQUE(actor_id, method, canonical_path, key). Indeks kolejki: `(event_id, id) WHERE status = 'WAITLISTED'`. UNIQUE `(event_id, event_sequence)` w outboxie. Indeksy zapytań użytkownika: `(user_id, created_at, id)`. Indeksy workera obejmują status i next_attempt_at oraz wyszukiwanie wcześniejszych niedostarczonych komunikatów danego event_id.

```sql
CREATE UNIQUE INDEX one_active_enrollment
ON enrollments (event_id, user_id)
WHERE status IN ('CONFIRMED', 'WAITLISTED');

ALTER TABLE seat_pools
  ADD CONSTRAINT capacity_valid CHECK (
    capacity >= 0 AND confirmed_count >= 0 AND confirmed_count <= capacity
  ),
  ADD CONSTRAINT waitlist_valid CHECK (
    waitlisted_count >= 0 AND
    (waitlist_limit IS NULL OR
      (waitlist_limit >= 0 AND waitlisted_count <= waitlist_limit))
  );
```

Wymagane kolumny mają NOT NULL. Retencja historii i danych osobowych wymaga ustalenia z zespołem. Dostarczone wpisy outboxu można archiwizować po 7 dniach w demonstracji. Niedostarczonych nie usuwamy. Klucze idempotencji trzymamy co najmniej 24 h, inbox odbiorcy co najmniej przez cały okres retry i ręcznego replay.

## 7. Przebieg transakcji i współbieżność

### Zapis

1. Zweryfikuj token, dane wejściowe, limit żądań i Idempotency-Key.
2. Otwórz UnitOfWork. Zarezerwuj klucz idempotencji w PostgreSQL lub odczytaj jego zakończony wynik. Rekord i odpowiedź zatwierdzamy razem ze zmianą biznesową.
3. `SELECT seat_pools ... FOR UPDATE`. Każda ścieżka zmieniająca zapisy blokuje tę samą pulę przed rekordami zapisów.
4. Pobierz `now` dopiero po blokadzie. Sprawdź okno, status i duplikat.
5. Domena wybiera CONFIRMED albo WAITLISTED. Zmień licznik i dodaj rekord. Zrób flush, aby otrzymać id.
6. Dodaj historię i komunikat z kolejnym numerem `event_sequence`. Numery powstają pod tą samą blokadą.
7. Zbuduj zwykły DTO odpowiedzi oraz snapshot. Zapisz odpowiedź idempotencji w tej samej transakcji.
8. COMMIT. Obiekty ORM nie opuszczają sesji jako odpowiedź. Zwróć DTO 201.
9. Opcjonalnie unieważnij cache po COMMIT. Błąd cache logujemy i ignorujemy z krótkim timeoutem.

W transakcji nie ma HTTP, Redis ani wysyłania e-maili. Rezerwacja klucza zawsze poprzedza blokadę puli. Unikalny konflikt klucza rozstrzygamy przez INSERT ON CONFLICT i odczyt wyniku po zakończeniu równoległej transakcji, nie przez kontynuację transakcji po nieobsłużonym IntegrityError.

### Rezygnacja

Zidentyfikuj event_id zapisu, zablokuj pulę, ponownie pobierz zapis z blokadą i sprawdź uprawnienia. CANCELLED nie wywołuje kolejnych skutków. Dla CONFIRMED zmniejsz licznik, pobierz pierwszego WAITLISTED po id, awansuj, zaktualizuj oba liczniki. Dodaj osobną historię i komunikat każdego przejścia. Wszystko zatwierdź jednym COMMIT.

### Zmiana konfiguracji / odwołanie

Przyjmuj polecenia tylko od zaufanej usługi M2. Pod blokadą sprawdź wersję, walidację dat i limitów. Zwiększenie limitu promuje tyle osób, ile jest miejsc. Odwołanie generuje osobne EnrollmentCancelled dla aktywnych zapisów, dzięki czemu nie tworzymy jednej ogromnej wiadomości z listą user_ids. Dla dużych wydarzeń czas operacji będzie dłuższy niż zwykłego zapisu, co mierzymy oddzielnie.

Stała kolejność blokad zmniejsza ryzyko deadlocków, ale nie zastępuje obsługi błędów blokad, timeoutu i bezpiecznego ponowienia transakcji. Startowo READ COMMITTED i `lock_timeout` 2 s jako konfigurowalna wartość testowa. Po przekroczeniu budżetu czasu API zwraca 503 z Retry-After, klient ponawia z tym samym kluczem.

## 8. Idempotencja żądań użytkownika

Dla mutujących POST wymagamy `Idempotency-Key` od klienta. Brak daje 400. Zakres klucza to aktor, metoda i kanoniczna ścieżka. Hash obejmuje znormalizowane body i parametry mające wpływ na wynik.

- Ten sam klucz i request_hash: zwróć pierwotny status, body i istotne nagłówki, także po restarcie API.
- Ten sam klucz i inne dane: 409 IdempotencyKeyConflict.
- Pierwsza transakcja wycofana: nie ma zatwierdzonego rekordu sukcesu, więc retry może wykonać operację.
- Timeout odpowiedzi po COMMIT: retry odczyta utrwalony wynik.
- Równoległe żądanie czeka na wynik pierwszej transakcji do ustalonego limitu. Przy timeout zwracamy 503, nie fikcyjny sukces.
- Trwale przechowujemy wyniki sukcesu. Błędy walidacji i odrzucone operacje można ocenić ponownie przy retry. Tę semantykę opisujemy w OpenAPI.

Redis nie jest magazynem tej gwarancji. Wygaśnięcie po 24 h kończy gwarancję odtworzenia odpowiedzi, ale indeks aktywnego zapisu nadal chroni przed duplikatem. Dla PUT konfiguracji gwarancję zapewniają source_version i hash konfiguracji.

## 9. Publiczne API modułu 4

Prefiks: `/api/v1`. JSON, daty ISO 8601 UTC. Listy stronicowane: limit domyślnie 50, maksymalnie 200, deterministyczny porządek i cursor.

| Metoda | Endpoint | Dostęp | Wynik |
|---|---|---|---|
| GET | /events/{event_id}/availability | publiczny dla publicznych wydarzeń | limit, liczby, status, estimated=true przy cache |
| POST | /events/{event_id}/enrollments | uczestnik | 201 + Location + stan zapisu |
| POST | /enrollments/{id}/cancel | właściciel lub organizator tego wydarzenia | 200 + stan po anulowaniu |
| GET | /enrollments/{id} | właściciel, właściwy organizator lub admin | status i bieżąca pozycja |
| GET | /me/enrollments | uczestnik | historia własnych zapisów |
| GET | /events/{event_id}/enrollments | właściwy organizator lub admin | stronicowana lista z filtrem status |
| POST | /events/{event_id}/enrollments/by-organizer | właściwy organizator lub admin | dodanie wskazanego user_id bez obchodzenia limitu |

Zwykły POST ignoruje user_id z body, aktora pobieramy z tokena. Cudzy organizator nie może odczytać listy ani zmieniać zapisu. Lista gościa nie zawiera danych uczestników. Bieżąca pozycja kolejki powstaje z liczby WAITLISTED o mniejszym id, a odczyt liczb i pozycji wykonujemy w spójnym snapshotcie/zapytaniu.

Przykład odpowiedzi:

```json
{
  "enrollment_id": 1001,
  "event_id": 42,
  "status": "WAITLISTED",
  "waitlist_position": 5
}
```

Pozycja jest aktualna w chwili rozstrzygnięcia, może się później zmienić. Historyczny replay idempotentnej odpowiedzi nie jest bieżącym odczytem pozycji.

Błędy `application/problem+json`: 400 brak klucza, 401 brak/niepoprawny token, 403 brak uprawnień, 404 brak zasobu, 409 duplikat/okno zamknięte/pełna kolejka/konflikt wersji lub klucza, 422 błędne dane, 429 limit, 503 baza lub timeout blokady. 429/503 może zawierać Retry-After. Nieujawniający szczegółów request_id ułatwia diagnostykę.

## 10. REST pomiędzy modułami

### Wejście do modułu 4

`PUT /internal/v1/events/{event_id}/seat-pool`, tożsamość usługi M2.

```json
{
  "source_version": 3,
  "title": "Warsztaty Python",
  "organizer_id": 9,
  "starts_at": "2026-12-01T10:00:00Z",
  "status": "OPEN",
  "capacity": 50,
  "waitlist_limit": 100,
  "registration_opens_at": "2026-11-20T08:00:00Z",
  "registration_closes_at": "2026-12-01T10:00:00Z",
  "cancellation_closes_at": "2026-12-01T09:00:00Z"
}
```

Pierwsze utworzenie 201, identyczny replay lub nowsza poprawna wersja 200. Odpowiedź zawiera source_version i liczniki. Brak puli oznacza 404 przy próbie zapisu uczestnika, a nie RegistrationClosed. Utracony ACK PUT można odtworzyć ponowieniem tej samej wersji.

### Wyjście do modułu 7

`POST {NOTIFICATIONS_BASE_URL}/internal/v1/enrollment-events`, JSON.
Nagłówki: `Authorization: Bearer <token-usługi>`, `Idempotency-Key: <message_id>`, `X-Request-ID`.

```json
{
  "message_id": "44c013e1-f59b-4fbb-90a2-3be54c15f268",
  "event_type": "PromotedFromWaitlist",
  "schema_version": 1,
  "event_id": 42,
  "event_sequence": 17,
  "occurred_at": "2026-11-15T12:00:00Z",
  "payload": {"enrollment_id": 1001, "user_id": 7}
}
```

Typy: ParticipantEnrolled, ParticipantWaitlisted, PromotedFromWaitlist, EnrollmentCancelled. Payload anulowania zawiera reason i previous_status. Wersja schematu jest niezależna od numeru event_sequence.

**Kontrakt ACK:** M7 zapisuje inbox z UNIQUE(message_id) i trwałe zadanie powiadomienia w jednej transakcji. Dopiero po COMMIT zwraca 200/201/204. Duplikat z tym samym hashem daje 200/204 i nie tworzy kolejnego zadania. Ten sam message_id z inną treścią daje 409 i alarm.

202 akceptujemy tylko po pisemnym uzgodnieniu, że oznacza trwały zapis inboxu. Sam kod 202 nie gwarantuje wykonania ani utrwalenia zadania. W bazowym kontrakcie nie jest ACK, nie oznaczamy delivered. ACK potwierdza przyjęcie przez M7, nie dostarczenie e-maila. Za retry samego e-maila odpowiada M7. Idempotencja inboxu nie daje automatycznie dokładnie jednego e-maila u zewnętrznego dostawcy.

W lokalnym demo token usługi pochodzi z .env. Docelowo osobna tożsamość usługi i zakres uprawnień. URL odbiorcy konfiguruje operator, nie użytkownik i nie payload wydarzenia.

## 11. Worker REST, retry i kolejność

1. Jeden aktywny worker zdobywa dedykowaną, utrzymywaną blokadę doradczą PostgreSQL. Utrata połączenia/blokady zatrzymuje wysyłkę. Drugi worker pozostaje w standby.
2. Co 0,5 s worker wybiera gotowe wiadomości. Dla danego event_id wysyła tylko najstarszą niedostarczoną wiadomość według event_sequence. Wcześniejsza wiadomość RETRY lub BLOCKED wstrzymuje późniejsze tego wydarzenia. Inne wydarzenia mogą postępować dalej.
3. Krótko odczytuje dane z bazy i zamyka transakcję odczytu. Nie trzyma blokady puli ani transakcji biznesowej podczas HTTP.
4. Wysyła POST przez współdzielony HTTPX Client z limitami połączeń, jawnymi timeoutami oraz bez automatycznego podążania za redirectem.
5. Po ACK aktualizuje delivered_at w osobnej krótkiej transakcji. Przerwanie przed aktualizacją oznacza ponowną wysyłkę tego samego message_id. Odbiorca deduplikuje.
6. Przy błędzie zapisuje attempts, next_attempt_at oraz last_error, bez usuwania zdarzenia.

Początkowe timeouty do pomiaru: connect 1 s, read 3 s, write 3 s, pool 1 s. To limity operacji sieciowych, a nie gwarantowany łączny czas całego żądania. Retry: exponential backoff 1, 2, 4, 8, 16, maksymalnie 60 s, z jitterem. Budżet np. 10 prób, później BLOCKED i ręczny replay po naprawie. Operator widzi zaległości. Gwarancja dostarczenia zależy od odzyskania usługi i wznowienia BLOCKED, nie jest bezwarunkowa.

| Wynik HTTP | Decyzja |
|---|---|
| 200/201/204 zgodne z kontraktem | oznacz delivered |
| timeout, błąd połączenia, 408, 429, 5xx | retry, dla 429/503 respektuj poprawny Retry-After |
| 400/404/409/422 | BLOCKED, log i naprawa kontraktu/danych |
| 401/403 | BLOCKED, napraw poświadczenia/uprawnienia |
| 202 bez trwałego ACK, 3xx lub inny nieuzgodniony status | BLOCKED, błąd kontraktu |

Stany dostarczenia: PENDING, RETRY, DELIVERED, BLOCKED. Replay zachowuje message_id i event_sequence. Nie wolno ręcznie oznaczać BLOCKED jako DELIVERED bez rzeczywistego przyjęcia. W scenariuszu utraconego ACK późniejsza wiadomość czeka, aż duplikat wcześniejszej uzyska ACK. M7 może dodatkowo śledzić ostatni event_sequence i kontrolować kolejność przetwarzania swoich zadań. Nie obiecujemy globalnej kolejności między wydarzeniami.

Semantyka: co najmniej raz w trakcie retry/replay, z deduplikacją u odbiorcy. Brak brokera oznacza, że M4 odpowiada za adresy odbiorców, retry, backlog i diagnostykę dostarczania.

## 12. Redis, obserwowalność i awarie

Redis jest opcjonalny. Cache dostępności ma TTL 30 s i służy tylko do wyświetlania. Odpowiedź rejestracji zawsze pochodzi z bazy. Początkowo można całkowicie pominąć cache. Jeśli go wdrażamy, po COMMIT unieważniamy wpis, zamiast zapisywać opóźnione snapshoty bez wersji. Bardziej wymagający wariant używa wersjonowanych aktualizacji. Czasowa nieaktualność nadal jest dopuszczalna.

Rate limit 20 mutacji/min/użytkownika jest propozycją startową. Operacja licznika i TTL musi być atomowa. Przy awarii opcjonalnego Redisa dopuszczamy fail-open i log, świadomie bez ochrony tego limitu. To nie zmienia kontroli miejsc ani idempotencji w PostgreSQL.

| Awaria | Zachowanie |
|---|---|
| M7 nie odpowiada | zapisy działają, outbox rośnie, retry i alarm |
| worker zatrzymany | zapisy działają, po restarcie worker kontynuuje backlog |
| ACK ginie | worker ponawia, inbox nie tworzy drugiego zadania |
| API pada po COMMIT | klient odtwarza wynik z Idempotency-Key |
| Redis niedostępny | odczyt z bazy, zapis działa, cache nie powoduje 5xx |
| PostgreSQL niedostępny | 503, bez obiecywania przydziału miejsca |
| M2 niedostępny | istniejące pule działają na ostatniej zatwierdzonej konfiguracji, brak nowych synchronizacji |

Logi: request_id, message_id, event_id, event_sequence, attempts, status HTTP, czas odpowiedzi. Bez tokenów i zbędnych danych osobowych. Metryki: latency zapisów, błędy, czas blokady, wielkość i wiek outboxu, BLOCKED, czas REST i rozbieżności liczników. ReconciliationJob odczytuje liczniki i faktyczne rekordy w spójnym snapshotcie, aby nie zgłaszać pozornych błędów. Nie naprawia ich automatycznie bez zbadania przyczyny.

Cele do sprawdzenia, nie wyniki: 100 prób zapisów/s przez 60 s na jedno wydarzenie, p95 < 300 ms na ustalonym sprzęcie, brak przekroczenia limitu. Cel dostarczenia REST przy zdrowym odbiorcy i bez backlogu: p95 < 2 s. Retry, odwołanie masowe i awarie mierzymy oddzielnie. Nie deklarujemy tych wartości jako gwarancji przed testem.

## 13. Warstwy, klasy i struktura

| Warstwa | Odpowiedzialność | Przykłady |
|---|---|---|
| api | HTTP, JWT, uprawnienia wejściowe, DTO, błędy | EnrollmentRouter, InternalPoolRouter |
| application | przypadki użycia, kolejność blokad i transakcji | EnrollmentCommandService, EnrollmentQueryService |
| domain | limity, statusy, okna i reguły awansu | SeatPool, Enrollment, DomainEvent |
| infrastructure | SQLAlchemy, HTTPX, opcjonalny Redis | SqlUnitOfWork, RestNotificationPublisher, OutboxRelay |

Szczegółowy model domeny (atrybuty, enumy, typy zdarzeń, krotności) jest w `uml/06-model-domeny.puml`.

Porty: UnitOfWork, SeatPoolRepository, EnrollmentRepository, IdempotencyRepository, OutboxRepository, NotificationPublisher, Clock i opcjonalny AvailabilityCache. Domena nie importuje FastAPI, SQLAlchemy ani HTTPX. UnitOfWork jawnie zapisuje historię oraz outbox przed COMMIT. Zdarzenia z enrollment_id powstają po nadaniu id lub korzystają ze stabilnego identyfikatora nadanego wcześniej. Nie tworzymy immutable DomainEvent z enrollment_id=None, aby później go zmieniać.

```text
eduevent4/
  main.py                    # FastAPI i składanie zależności
  worker.py                  # OutboxRelay i kontrole
  config.py
  api/
    routers/enrollments.py
    routers/internal_pools.py
    routers/organizer.py
    dependencies.py
    schemas.py
    errors.py
  application/
    commands.py
    queries.py
    dto.py
    ports.py
  domain/
    model.py
    events.py
    exceptions.py
  infrastructure/
    db/                      # mapowanie, repozytoria, UnitOfWork
    http/notifications.py    # HTTPX i klasyfikacja odpowiedzi
    outbox_relay.py
    reconciliation.py
    redis/                   # opcjonalny cache/rate limit
    clock.py
alembic/
tests/unit/
tests/integration/
tests/contracts/
tests/load/
stubs/notifications/         # inbox i kontrolowane błędy HTTP
docker-compose.yml
.env.example
```

Ustawienia: DATABASE_URL, JWT_ISSUER, JWT_AUDIENCE, JWT_VERIFY_KEY/JWKS, NOTIFICATIONS_BASE_URL, SERVICE_TOKEN, OUTBOX_POLL_INTERVAL_MS=500, HTTP_CONNECT_TIMEOUT_S=1, HTTP_READ_TIMEOUT_S=3, HTTP_WRITE_TIMEOUT_S=3, HTTP_POOL_TIMEOUT_S=1, RETRY_MAX_ATTEMPTS=10, RETRY_MAX_DELAY_S=60, IDEMPOTENCY_TTL_S=86400. REDIS_URL i rate limit są opcjonalne. Wersje obrazów przypinamy po teście kompatybilności.

## 14. Plan testów

| ID | Scenariusz | Kryterium |
|---|---|---|
| T1 | wolne miejsce / pełna pula / pełna kolejka | poprawny status lub błąd, poprawne liczniki |
| T2 | granice okien i strefy czasowe | kontrolowane przyjęcie/odmowa |
| T3 | rezygnacja CONFIRMED i WAITLISTED | awans tylko po zwolnieniu miejsca |
| T4 | zwiększenie/zmniejszenie limitu | FIFO i odrzucenie zbyt małego limitu |
| T5 | duplikat oraz ponowny zapis po rezygnacji | jeden aktywny rekord, nowy id po rezygnacji |
| T6 | 200 różnych użytkowników / 50 miejsc | 50 CONFIRMED i 150 WAITLISTED przy wystarczającym limicie |
| T7 | równoległe zapisy, anulacje, konfiguracja | inwarianty, brak wyprzedzania przyjętej kolejki |
| T8 | ten sam klucz 2x, równolegle, po restarcie | ten sam wynik, jeden skutek |
| T9 | ten sam klucz, inny payload | 409 |
| T10 | API pada po COMMIT przed odpowiedzią | replay wyniku z PostgreSQL |
| T11 | awaria przed COMMIT | brak częściowych zmian, historii i outboxu |
| T12 | REST 200/201/204 i deduplikacja odbiorcy | delivered po trwałym ACK, jedno zadanie inbox |
| T13 | utracony ACK lub restart po wysłaniu | retry tego samego message_id, bez drugiego zadania |
| T14 | timeout, 429/503 i Retry-After | poprawny backoff i zachowane dane |
| T15 | 400/401/403/409/422/202/3xx | BLOCKED i widoczna diagnostyka |
| T16 | wcześniejszy komunikat RETRY/BLOCKED | późniejszy event_sequence tego wydarzenia nie wyprzedza |
| T17 | niedostępny M7 przez 5 minut | zapisy działają, potem backlog i replay |
| T18 | błędny JWT, cudzy organizator, brak tokena usługi | odmowa i brak ujawnienia list |
| T19 | M2 PUT: replay/stara wersja/utracony ACK | stabilny wynik, brak cofnięcia konfiguracji |
| T20 | anulowanie całego wydarzenia | historia i komunikaty wszystkich aktywnych zapisów |
| T21 | niedostępny Redis po COMMIT | sukces zapisu, dane można odczytać z bazy |
| T22 | load test i odtworzenie workera | raport pomiarów i brak naruszeń inwariantów |

Testy blokad i indeksów uruchamiamy na PostgreSQL, nie na SQLite. Stub M7 ma trwały inbox i tryby: sukces, timeout po przyjęciu, 429, 503, błąd kontraktu. Testy odbiorcy sprawdzają trwałe przyjęcie, nie fikcyjny endpoint zawsze zwracający 200.

## 15. Backlog i kolejność implementacji

| Etap | Prace | Gotowe, gdy |
|---|---|---|
| 0. Kontrakty | role, reguły dat, właściciel puli, endpointy M2/M7, ACK | zespół akceptuje przykłady request/response i podział danych |
| 1. Domena | SeatPool, Enrollment, enumy, promocja, Clock | testy T1–T4 bez bazy |
| 2. Baza | migracje, indeksy, repozytoria, historia, UoW | atomowe zapisy i poprawne ograniczenia |
| 3. Transakcje | register/cancel/configure, liczniki, blokady | T5–T7 i T20 na prawdziwej bazie |
| 4. API i idempotencja | JWT, role, DTO, błędy, zapis odpowiedzi | T8–T11 i T18, OpenAPI z przykładami |
| 5. REST integracji | synchronizacja M2, outbox, worker HTTPX, inbox stub | T12–T19 i demonstracja awarii |
| 6. Dostarczenie | Docker Compose, healthcheck, CI, dokumentacja | nowa osoba uruchamia projekt z README |
| 7. Pomiary i rozszerzenia | obciążenie, opcjonalny Redis/nginx/repliki | T21–T22 i raport rzeczywistych wyników |

P0: brak nadmiarowych miejsc, FIFO, idempotencja, uprawnienia, trwałość. P1: REST worker z retry i obsługą awarii. P2: cache i repliki, dopiero po wynikach pomiaru.

Przykładowy podział prac niezależnie od liczby osób: domena i testy / baza i transakcje / API i autoryzacja / kontrakty REST, worker i integracja. Jedna osoba może realizować kilka zakresów. Każda zmiana kontraktu wymaga wspólnego review.

## 16. Demonstracja i artefakty końcowe

Demo: pula dwóch miejsc, trzech uczestników, trzecia osoba w kolejce. Anulacja pierwszej promuje trzecią. Wyłączamy M7, wykonujemy zapis i pokazujemy sukces oraz zaległy outbox. Włączamy M7, worker dostarcza zdarzenia. Powtarzamy żądanie z tym samym kluczem i pokazujemy jeden skutek. Na końcu równoległy test ostatniego miejsca.

Do oddania: specyfikacja wymagań, backlog, UML (architektura, klasy, model domeny, zapis, dostarczenie REST, anulowanie), model bazy, repozytorium z historią, prototyp, dokumentacja techniczna i użytkowa, plan/wyniki testów, README uruchomienia, raport podziału prac i prezentacja. Notatki do wystąpienia są w prezentacji. Ten plan opisuje prace przyszłe, nie zastępuje wyników testów ani działającego kodu.

## 17. Uzasadnienie decyzji

- PostgreSQL i blokada puli: jeden punkt rozstrzygnięcia przydziału miejsc.
- REST zamiast brokera: uzgodniona zmiana zespołu, prostszy wspólny kontrakt HTTP.
- Outbox pozostaje: brak utraty informacji między COMMIT i HTTP.
- Idempotencja w bazie: odtwarzalny wynik pomimo restartu API i awarii opcjonalnego Redisa.
- Jeden worker w MVP: prostszy porządek, z jawnym limitem przepustowości. Skalowanie dopiero po pomiarach.
- Raporty przez GET: brak dodatkowego push i stanu dostarczenia bez realnej potrzeby.
- Repliki i cache opcjonalnie: nie są warunkiem poprawności logiki.

## 18. Źródła techniczne

- Projekt wejściowy: ARCHITEKTURA.md v0.2 i cztery diagramy UML dostarczone przez zespół.
- Blokady PostgreSQL: https://www.postgresql.org/docs/current/explicit-locking.html
- Ograniczenia CHECK i UNIQUE: https://www.postgresql.org/docs/current/ddl-constraints.html
- Timeouty HTTPX: https://www.python-httpx.org/advanced/timeouts/
- Semantyka 202 Accepted: https://www.rfc-editor.org/rfc/rfc9110.html#name-202-accepted

Diagramy w katalogu `uml/` są źródłami PlantUML z monochromatycznym stylem. Kontrakty endpointów są propozycją modułu 4 do zatwierdzenia przez pozostałe zespoły.
