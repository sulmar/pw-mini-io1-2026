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

## Zadanie — Projektowanie architektury

Na podstawie własnego projektu:

1. Zidentyfikuj główne komponenty systemu i określ ich odpowiedzialności.
2. Przygotuj **diagram komponentów UML w PlantUML**, przedstawiający komponenty, ich zależności oraz sposób komunikacji.
3. Określ, które komponenty komunikują się synchronicznie, a które asynchronicznie.
4. **Uzasadnij 2–3 decyzje architektoniczne**, opisując:
   - Problem i rozważane alternatywy.
   - Wybrane rozwiązanie i jego uzasadnienie.
   - Konsekwencje podjętej decyzji.

**Rezultat:** katalog docs/architecture/ zawierający diagram komponentów, opis ich odpowiedzialności oraz uzasadnienia decyzji architektonicznych.