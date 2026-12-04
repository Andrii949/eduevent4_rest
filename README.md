# EduEvent 4: plan REST i prezentacja

- `ARCHITEKTURA_REST.md`: pełna architektura, kontrakty, model danych, awarie, testy i backlog.
- `uml/*.puml`: sześć monochromatycznych diagramów PlantUML zgodnych z nowym planem.
- Prezentacja jest osobnym plikiem PowerPoint i wersją PDF. Slajdy opisują planowaną implementację.

Źródła początkowe: `/Users/mikhailkandalov/Downloads/eduevent4/ARCHITEKTURA.md` i katalog `uml` z wersji 0.2.

Przed implementacją zespół musi uzgodnić kontrakt modułu 2, endpoint odbiorczy modułu 7 i trwały ACK. Proponowane nazwy nie są potwierdzeniem istniejącego API innych grup.

Diagramy można otworzyć w PlantUML Integration lub wygenerować lokalnym PlantUML:

```sh
java -jar plantuml.jar -charset UTF-8 -tsvg uml/*.puml
```

Pełny plan jest dokumentem projektowym. Działający kod, migracje i wyniki testów będą rezultatami kolejnych etapów.
