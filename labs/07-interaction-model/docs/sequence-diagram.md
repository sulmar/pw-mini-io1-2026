# Diagram sekwencji UML – stosowana notacja

Diagram sekwencji (*Sequence Diagram*) pokazuje, kto z kim się komunikuje, w jakiej kolejności i pod jakimi warunkami. Przykłady dotyczą wyznaczania ścieżki do czynnego automatu z kawą.

**Czytaj diagram od góry do dołu.** Położenie komunikatów pokazuje kolejność zdarzeń; odstępy pionowe zwykle nie określają czasu ich trwania. Ilustracje poniżej są schematami poszczególnych symboli, a nie osobnymi pełnymi diagramami.

## Dziewięć symboli

Fragmenty w tabeli wstawia się między `@startuml` a `@enduml`.

| Symbol | Element | Opis | W PlantUML |
| --- | --- | --- | --- |
| ![Aktor](images/sequence-diagram/actor.svg) | **Aktor** (Actor) | Osoba lub system zewnętrzny inicjujący interakcję. Przykład: Student. | `actor Student` |
| ![Uczestnik](images/sequence-diagram/participant.svg) | **Uczestnik** (Participant) | Obiekt, komponent lub usługa biorąca udział w interakcji. Przykład: Asystent AI, Katalog miejsc, Planer trasy. | `participant "Asystent AI" as Assistant` |
| ![Linia życia](images/sequence-diagram/lifeline.svg) | **Linia życia** (Lifeline) | Pionowa, przerywana linia uczestnika w czasie trwania interakcji. Upływ czasu idzie w dół diagramu. | Rysowana automatycznie |
| ![Pasek aktywacji](images/sequence-diagram/activation.svg) | **Pasek aktywacji** (Execution Specification) | Wąski prostokąt na linii życia: okres wykonywania zachowania przez uczestnika. | `activate`, `deactivate` |
| ![Komunikat synchroniczny](images/sequence-diagram/synchronous-message.svg) | **Komunikat synchroniczny** (Synchronous Message) | Ciągła linia z wypełnionym grotem. Nadawca czeka na zakończenie wywołania. | `->` |
| ![Komunikat zwrotny](images/sequence-diagram/reply-message.svg) | **Komunikat zwrotny** (Reply Message) | Przerywana linia: odpowiedź na wcześniejsze wywołanie, np. zwrócenie wyniku. | `-->` |
| ![Pętla](images/sequence-diagram/loop.svg) | **Pętla** (Loop) | Ramka obejmująca komunikaty powtarzane, dopóki spełniony jest warunek. | `loop warunek` … `end` |
| ![Alternatywa](images/sequence-diagram/alt.svg) | **Alternatywa** (Alternative) | Ramka z wariantami rozdzielonymi przerywaną linią; wykonywany jest jeden wariant. | `alt warunek` … `else` … `end` |
| ![Warunek dozoru](images/sequence-diagram/guard.svg) | **Warunek dozoru** (Guard) | Wyrażenie logiczne w nawiasach kwadratowych ograniczające wariant interakcji. | Tekst po `alt` lub `loop` |

## Uwagi do zapisu

- `->` oraz `-->` określają wygląd strzałek w PlantUML. Znaczenie wywołania i odpowiedzi wynika również z modelowanego scenariusza. `-->>` pozwala uzyskać przerywaną strzałkę z otwartym grotem, jak na ilustracji komunikatu zwrotnego.
- Dla `alt` i `else` podajemy treść warunku bez dodatkowych nawiasów — PlantUML umieszcza nawiasy w prezentacji warunku. Warunki „istnieją czynne automaty” i „brak czynnych automatów” wzajemnie się wykluczają. W ogólnym przypadku UML, jeśli kilka warunków `alt` jest prawdziwych, wybór gałęzi nie jest określony; bez spełnionego warunku i bez wariantu `else` żadna gałąź nie musi się wykonać.
- „Dla każdego automatu” jest opisem iteracji, nie wyrażeniem logicznym. Przykładowy logiczny warunek kontynuacji pętli to „pozostały niesprawdzone automaty”.
- Paski aktywacji nie są rysowane tu dla każdego uczestnika. Ich brak nie oznacza, że uczestnik nie wykonuje żadnej pracy.

## Pełny przykład — automat z kawą

Poniższy kod zachowuje scenariusz źródłowy. Blok można skopiować do narzędzia obsługującego PlantUML.

```plantuml
@startuml

title Wyznaczanie ścieżki do czynnego automatu z kawą

actor Student
participant "Asystent AI" as Assistant
participant "Katalog miejsc" as Catalog
participant "Automat z kawą" as Machine
participant "Planer trasy" as RoutePlanner

Student -> Assistant: Jak dotrzeć do czynnego automatu z kawą?
activate Assistant

Assistant -> Catalog: Wyszukaj automaty z kawą
Catalog --> Assistant: Lista automatów

loop Dla każdego automatu
    Assistant -> Machine: Sprawdź stan
    Machine --> Assistant: Aktualny stan
end

alt Istnieją czynne automaty
    Assistant -> RoutePlanner: Wyznacz najkrótszą ścieżkę\n(pozycja studenta, czynne automaty)
    activate RoutePlanner
    RoutePlanner --> Assistant: Najkrótsza ścieżka
    deactivate RoutePlanner
    Assistant --> Student: Wskazówki dotarcia
else Brak czynnych automatów
    Assistant --> Student: Brak dostępnych automatów
end

deactivate Assistant
@enduml
```

### Jak odczytać scenariusz

1. Student pyta asystenta o drogę do czynnego automatu z kawą.
2. Asystent pobiera listę automatów z katalogu miejsc.
3. W pętli sprawdza stan każdego automatu.
4. Jeśli istnieją czynne automaty, zleca planerowi wyznaczenie najkrótszej ścieżki i przekazuje wskazówki studentowi.
5. Jeśli żaden automat nie jest czynny, informuje studenta o braku dostępnych automatów.

## Umieszczenie w repozytorium GitHub

Rozpakuj ZIP w katalogu repozytorium, zachowując poniższą strukturę, i dodaj wszystkie pliki do repozytorium:

```text
sequence-diagram.md
images/
└── sequence-diagram/
    ├── actor.svg
    ├── participant.svg
    ├── lifeline.svg
    ├── activation.svg
    ├── synchronous-message.svg
    ├── reply-message.svg
    ├── loop.svg
    ├── alt.svg
    └── guard.svg
```

Tabela korzysta z lokalnych plików SVG przez względne ścieżki. Ilustracje mają własne białe tło, aby pozostały czytelne także przy ciemnym motywie strony. Nie wymagają zewnętrznego serwera ani rozszerzenia przeglądarki. Blok `plantuml` jest kodem źródłowym; jego wyrenderowanie jako pełnego diagramu wymaga narzędzia obsługującego PlantUML.

## Źródła

- [PlantUML — diagramy sekwencji: deklaracje, strzałki, grupowanie i aktywacja](https://plantuml.com/sequence-diagram).
- [OMG — specyfikacja UML 2.5.1](https://www.omg.org/spec/UML/2.5.1), rozdział 17 „Interactions”.
