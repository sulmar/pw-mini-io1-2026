# Inżynieria Oprogramowania 1

## Laboratorium 07

### Jak podzielić system na części?

---

**Marcin Sulecki** [marcin.sulecki@sulmar.pl](mailto:marcin.sulecki@pw.edu.pl)

Od wymagań do struktury. Podział systemu na komponenty, określenie ich odpowiedzialności oraz sposobu komunikacji.

## Architektura systemu

Architektura systemu określa, z jakich części składa się system, za co odpowiada każda z nich oraz w jaki sposób ze sobą współpracują.

Diagram komponentów UML pozwala przedstawić:

- **Komponenty (Component)** – części systemu realizujące określone odpowiedzialności.
- **Interfejsy dostarczane (Provided Interface)** – usługi udostępniane przez komponent.
- **Interfejsy wymagane (Required Interface)** – usługi potrzebne komponentowi do działania.
- **Zależności (Dependency)** – relacje wskazujące, które komponenty korzystają z innych komponentów.
- **Połączenia (Connector)** – sposób powiązania współpracujących komponentów.

Nie każdy komponent musi być osobną aplikacją lub mikroserwisem. Podział systemu powinien wynikać przede wszystkim z wymagań, odpowiedzialności oraz przewidywanych zmian.


### Czym się różnią **Interfejsy dostarczane *(Provided Interface)*** a **Interfejsy wymagane *(Required Interface)***?

Najłatwiej wyjaśnić to na przykładzie aplikacji [TupZak](https://github.com/sulmar/tup-zak/blob/main/docs/architecture/readme.md).

Mamy dwa komponenty:
- Asystent AI – odpowiada na pytania studentów.
- Katalog miejsc – przechowuje i wyszukuje informacje o miejscach na kampusie.

Student pyta: „Gdzie znajduje się sala 101?”.

Asystent AI potrzebuje możliwości wyszukania sali, a Katalog miejsc udostępnia taką możliwość.

| | Interfejs dostarczany | Interfejs wymagany |
|---|---|---|
| Pytanie | Co oferuję innym? | Czego potrzebuję od innych? |
| Komponent | Katalog miejsc | Asystent AI |
| Interfejs | Wyszukiwanie miejsc | Wyszukiwanie miejsc |
| Symbol UML | Kółko (lollipop) | Półkole (socket) |

Ten sam interfejs jest dostarczany przez jeden komponent i wymagany przez drugi.

**Przykład w C#**

Interfejs określa kontrakt pomiędzy komponentami:

```csharp
public interface IPlaceCatalog
{
    Place Find(string name);
}
```

**Interfejs dostarczany (Provided Interface)** – komponent implementuje interfejs:

```csharp
public class PlaceCatalog : IPlaceCatalog
{
    public Place Find(string name)
    {
        // Wyszukiwanie miejsca w bazie danych
    }
}
```

**Interfejs wymagany (Required Interface)** – komponent korzysta z interfejsu:

```csharp
public class AiAssistant(IPlaceCatalog catalog)
{
    public Place FindPlace(string name)
    {
        return catalog.Find(name);
    }
}
```

**Jak zapamiętać?**

Można posłużyć się analogią z życia codziennego:
- 🔌 Gniazdko elektryczne – dostarcza energię.
- 💻 Laptop z zasilaczem – wymaga energii.

Jeżeli interfejsy są zgodne, urządzenia mogą ze sobą współpracować.

Podobnie w architekturze oprogramowania komponent może jednocześnie dostarczać własne usługi i wymagać usług innych komponentów.

### Różne rodzaje baz danych

Każdy komponent, który przechowuje dane, musi wybrać sposób ich zapisu. Żadna baza nie jest uniwersalna, dlatego system często łączy kilka typów.

| Typ | Ikona | Opis | Przykład użycia | Przykłady technologii |
|:---|:---:|:---|:---|:---|
| **Relacyjna** | ![relacyjne](img/bazy/relacyjne.svg) | Tabele powiązane kluczami obcymi, transakcje ACID | Zamówienia, rejestracja studentów | PostgreSQL, SQLite, DuckDB |
| **Dokumentowa** | ![dokumentowe](img/bazy/dokumentowe.svg) | Elastyczne dokumenty (np. JSON) o zmiennej strukturze | Katalog produktów, umowy | MongoDB |
| **Klucz-wartość** | ![klucz-wartość](img/bazy/klucz-wartosc.svg) | Bardzo szybki dostęp po unikalnym kluczu | Cache, sesje | Redis |
| **Grafowa** | ![grafowe](img/bazy/grafowe.svg) | Węzły i krawędzie opisujące zależności | Relacje między miejscami, znajomości | Neo4j, JanusGraph |
| **Szeregów czasowych** | ![szeregów czasowych](img/bazy/szeregow-czasowych.svg) | Zapis i agregacja danych w czasie | Odczyty czujników, metryki | InfluxDB |
| **Wektorowa** | ![wektorowe](img/bazy/wektorowe.svg) | Wyszukiwanie elementów o podobnym znaczeniu (embeddingi) | Wyszukiwanie semantyczne, asystent AI | Qdrant, PostgreSQL pgvector |


## Zadanie — Projektowanie architektury

Na podstawie własnego projektu:

1. Zidentyfikuj główne komponenty systemu i określ ich odpowiedzialności.
2. Przygotuj **diagramy C4**, przedstawiające kontekst, kontenery, komponenty i kod (wykorzystaj wcześniejszy diagram klas UML).
3. Określ, które komponenty komunikują się synchronicznie, a które asynchronicznie.
4. **Uzasadnij 2–3 decyzje architektoniczne**, opisując:
   - Problem i rozważane alternatywy.
   - Wybrane rozwiązanie i jego uzasadnienie.
   - Konsekwencje podjętej decyzji.

**Rezultat:** katalog docs/architecture/ zawierający diagram komponentów, opis ich odpowiedzialności oraz uzasadnienia decyzji architektonicznych.
