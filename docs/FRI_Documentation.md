# DOKUMENTACJA PROJEKTOWA MAS

**Nazwa Projektu:** FRi — Formula Race Intelligence
**Wersja:** 1.0 | **Data:** ________________ | **Autor:** Andrii Mazurchuk | **Numer indeksu:** s28436

PJATK // MAS

> This is the final documentation file. `template.md` and `FRI_Architecture.md` are references only — do not edit them.
> `[TODO]` markers indicate content that must be filled before submission.

---

## Spis treści

1. [Wymagania użytkownika (historyjka)](#1-wymagania-użytkownika-historyjka)
2. [Diagramy przypadków użycia (wymagania funkcjonalne)](#2-diagramy-przypadków-użycia-wymagania-funkcjonalne)
3. [Wymagania niefunkcjonalne](#3-wymagania-niefunkcjonalne)
4. [Diagram klas – analityczny](#4-diagram-klas--analityczny)
5. [Diagram klas – projektowy](#5-diagram-klas--projektowy)
6. [Scenariusz przypadku użycia](#6-scenariusz-przypadku-użycia)
7. [Diagram aktywności dla przypadku użycia](#7-diagram-aktywności-dla-przypadku-użycia)
8. [Diagram stanu dla klasy](#8-diagram-stanu-dla-klasy)
9. [Projekt GUI](#9-projekt-gui)
10. [Omówienie decyzji projektowych i skutków analizy dynamicznej](#10-omówienie-decyzji-projektowych-i-skutków-analizy-dynamicznej)

---

## 1. Wymagania użytkownika (historyjka)

### 1.1. Kontekst i tło

Formula 1 generates a vast amount of structured data across every season: race results, qualifying times, pit stop records, driver contracts, championship standings, and circuit details. This data is publicly available but scattered — spread across official sources, statistics websites, and spreadsheets — with no single tool that allows an analyst to browse, filter, and compare it interactively in one place.

FRi (Formula Race Intelligence) is a desktop analytics application designed for F1 data analysts who need to work with this data offline, across multiple seasons, with full control over the dataset. The system stores all data locally and provides a structured, tab-based interface for browsing drivers, races, teams, and seasons, as well as an analytics view for comparing driver performance across a selected season. The primary value is not raw data access but the ability to navigate the relationships between entities — a driver's full race history, a race's full results grid, a team's contract history — and to derive comparative insights through the analytics module.

### 1.2. Historyjka użytkownika

> Draft — review and finalise the narrative before submission.

- As an F1 data analyst, I want to track all Formula 1 drivers — their race numbers, nationalities, debut years, championship titles, career status, and career statistics.
- I want to record each season's race calendar: the Grand Prix name, circuit, date, round number, and number of laps.
- For each race, I want to store race results per driver: starting grid position, finishing position or DNF reason, points scored, and whether the driver set the fastest lap.
- I want to track qualifying sessions separately: Q1, Q2, Q3 lap times and final grid position per driver per race.
- I want to manage constructor teams — name, nationality, founding year, and which engine supplier powers them.
- I want to record driver contracts: which driver drove for which team, from which season to which, and at what annual salary. A driver may return to the same team in a later era, so duplicate pairs must be allowed.
- I want to view championship standings — driver standings (total points, wins, final position) and constructor standings — per season.
- I want to compare driver performance across races: cumulative points progression, grid-to-finish position delta, and fastest laps.
- I want to browse circuits: name, country, total length in km, and their individual sectors with lengths and types.
- I want to track pit stop data within each race result: lap number, duration in seconds, and tyre compound used.

---

## 2. Diagramy przypadków użycia (wymagania funkcjonalne)

### 2.1. Aktorzy systemu

| Aktor | Opis roli |
|---|---|
| **Analyst** | Primary user — browses, queries, and compares F1 data. Read-only interaction with all screens. |

### 2.2. Diagram przypadków użycia – widok ogólny

[TODO — insert UML Use Case Diagram image here. Source: `docs/FRI/usecase.puml` (to be created).]

**Use Case List:**

| ID | Przypadek użycia | Aktor | Extends / Includes |
|---|---|---|---|
| UC01 | Browse drivers | Analyst | — |
| UC02 | View driver race history | Analyst | includes UC01 |
| UC03 | View driver qualifying history | Analyst | includes UC01 |
| UC04 | View driver contracts | Analyst | includes UC01 |
| UC05 | Browse races by season | Analyst | — |
| UC06 | View race results | Analyst | includes UC05 |
| UC07 | View qualifying results for a race | Analyst | includes UC05 |
| UC08 | Browse seasons — standings and calendar | Analyst | — |
| UC09 | Browse teams | Analyst | — |
| UC10 | View team driver history | Analyst | includes UC09 |
| UC11 | Compare driver performance (analytics) | Analyst | includes UC01, uses UC02 |

**Wybrany nietrywialny przypadek użycia:** UC11 — Compare Driver Performance

Uzasadnienie: Includes UC01 (Browse Drivers) for driver selection, uses UC02 data (race history) for chart computation, and produces derived aggregates across M:N associations (Driver × Race via RaceResult). Contains an alternative flow for seasons with no race data.

---

## 3. Wymagania niefunkcjonalne

- **Persistence:** All data is stored in a SQLite database (`fri.db`). Hibernate 6 manages all ORM operations. Schema is auto-generated from JPA annotations on first run (`hbm2ddl.auto=update`). Sample data is seeded programmatically on first run if the database is empty.
- **Language:** Java SE.
- **GUI framework:** JavaFX.
- **Build tool:** Maven.
- **Performance:** Application startup must complete in under 5 seconds on a modern machine.
- **Data integrity:** All cross-object associations are maintained bidirectionally. Business invariants (unique race number, unique round per season, finishPosition XOR dnfReason, etc.) are enforced at the domain layer.
- **Usability:** GUI follows the tab-based layout defined in `docs/FRI/ui_mockup.html`. Selecting an item in a list panel must immediately update the detail panel without additional user action.
- **Readability:** All diagrams must be legible at A4 / 100% zoom. Strict UML notation throughout.

---

## 4. Diagram klas – analityczny

### 4.1. Diagram

[TODO — insert analytical UML Class Diagram image here. Source: `docs/FRI/domain_model.puml` (to be created). Must show all 15 classes, all 12 relations, multiplicities, and composition diamonds.]

**Inwentarz klas (15 klas):**

| # | Klasa | Rodzaj |
|---|---|---|
| 1 | `FullName` | Value object (complex attribute) |
| 2 | `Driver` | Core entity |
| 3 | `Team` | Constructor organisation |
| 4 | `Car` | Composition part of Team |
| 5 | `EngineSupplier` | Engine manufacturer |
| 6 | `Season` | A year of competition |
| 7 | `Race` | A single event |
| 8 | `Circuit` | Race track |
| 9 | `Sector` | Composition part of Circuit |
| 10 | `RaceResult` | Association class: Driver × Race |
| 11 | `QualifyingResult` | Association class: Driver × Race (qualifying) |
| 12 | `Contract` | Association class: Driver × Team |
| 13 | `DriverStanding` | Association class: Driver × Season |
| 14 | `ConstructorStanding` | Association class: Team × Season |
| 15 | `PitStop` | Composition part of RaceResult |

**Inwentarz relacji (12 relacji):**

| ID | Relacja | Typ | Krotność |
|---|---|---|---|
| R1 | Driver ↔ Race via `RaceResult` | M:N association class | 1 driver → * results; 1 race → * results |
| R2 | Driver ↔ Race via `QualifyingResult` | M:N association class | 1 driver → * qualifying results |
| R3 | Driver ↔ Team via `Contract` (bag) | M:N association class | Same (driver, team) pair allowed multiple times |
| R4 | Driver ↔ Season via `DriverStanding` | M:N association class | 1 driver → * standings (one per season) |
| R5 | Team ↔ Season via `ConstructorStanding` | M:N association class | 1 team → * standings |
| R6 | Season `1──*` Race | 1:N | Season owns its race calendar |
| R7 | Race `*──1` Circuit | N:1 | Many races may be held at the same circuit |
| R8 | Team `◆──*` Car | Composition 1:N | Team owns ≥ 1 cars |
| R9 | Circuit `◆──*` Sector | Composition 1:N | Circuit owns ≥ 3 sectors |
| R10 | RaceResult `◆──*` PitStop | Composition 1:N | A result may have 0..* pit stops |
| R11 | Team `*──1` EngineSupplier | N:1 | Many teams may share a supplier |
| R12 | Driver `◆──1` FullName | Composition (complex attribute) | Driver owns exactly one FullName |

---

## 5. Diagram klas – projektowy

### 5.1. Diagram

[TODO — insert design UML Class Diagram image here. Must include Java types, visibility modifiers, static members, interfaces, and generics. Source: to be created.]

**Decyzje translacji UML → Java:**

| Konstrukt UML | Implementacja Java | Uzasadnienie |
|---|---|---|
| M:N association class | Separate class with refs to both ends; both ends hold a collection | No native association class in Java |
| M:N bag (Contract) | `List<Contract>` on both sides — no uniqueness check | Allows same (Driver, Team) pair in multiple eras |
| Optional attribute | `Optional<T>` getter; raw nullable backing field | Never store `Optional` as a field |
| Repeating + unique (`championshipYears`) | `TreeSet<Integer>`; unmodifiable getter | Order + uniqueness both enforced |
| Repeating + non-unique (`middleNames`) | `ArrayList<String>`; unmodifiable getter | Duplicates allowed |
| Composition (Car, Sector, PitStop) | Owner constructs and holds the part; part stores owner ref | No native composition in Java |
| Complex attribute (FullName) | Separate class; Driver constructs it via composition | No value-object primitive in Java |
| Static attribute | `private static` field; static getter/setter | Direct Java support |
| Derived attribute | Pure method; no backing field | Direct Java support |
| `finishPosition` XOR `dnfReason` | Two nullable fields; cross-nulling in setters | Explicit invariant enforced in both setters |

**Dodatki z analizy dynamicznej:**

| Dodatek | Klasa | Źródło |
|---|---|---|
| `statusChangedDate : LocalDate` (optional) | `Driver` | State diagram — every career status transition has a meaningful date |
| `findByDriverAndSeason(Driver, Season)` | `RaceResultRepository` | Activity diagram — points progression requires filtered, ordered fetch |

---

## 6. Scenariusz przypadku użycia

### 6.1. Identyfikacja przypadku użycia

| Pole | Wartość |
|---|---|
| **Nazwa** | UC11 — Compare Driver Performance |
| **Aktor inicjujący** | Analyst |
| **Warunek wstępny** | Application running; at least one Season with Races and RaceResults loaded in the database. |
| **Warunek końcowy (sukces)** | Three charts rendered: cumulative points progression, grid-to-finish delta, constructor standings bar — for the selected season and two drivers. |
| **Warunek końcowy (porażka)** | Chart area remains empty. An inline error message is displayed explaining the cause (no data, or system error). Driver selectors are disabled. No crash occurs — the application remains usable on other tabs. |

### 6.2. Scenariusz główny

1. Analyst navigates to the Analytics tab.
2. System displays Analytics tab: season selector, Driver A selector, Driver B selector, empty chart area.
3. Analyst selects a Season. *(includes UC01 — system populates driver selectors with drivers who have a DriverStanding in this season)*
4. Analyst selects Driver A from the first selector.
5. Analyst selects Driver B from the second selector.
6. System computes:
   - Cumulative points per round for each driver (iterates Season.races ordered by round; sums RaceResult.pointsScored for each driver).
   - Grid-to-finish delta per race for each driver (`startingGrid − finishPosition`; DNF = 0 delta).
   - Constructor standings totals for all teams in the season.
7. System renders three charts: points progression (line), grid-delta (bar), constructor standings (horizontal bar).
8. Analyst changes one driver selector.
9. System recomputes and re-renders all three charts immediately.

### 6.3. Scenariusze alternatywne

- **Alt. 3a — season has no races:** At step 3, system detects no Races for the selected Season, displays "No race data for this season", disables driver selectors and chart area.

- **Alt. 4a — Driver A has no RaceResults in the selected season:** At step 4, system detects no RaceResults for Driver A in this season. Driver A's chart line renders as flat (zero points throughout). A warning label is shown beneath the chart: "No race data for [Driver A] in [Season]."
- **Alt. 5a — Driver B has no RaceResults in the selected season:** Same behaviour as Alt. 4a, mirrored for Driver B.
- **Alt. 5b — Driver A and Driver B are the same driver:** At step 5, if the Analyst selects the same driver in both selectors, system renders a single line for that driver in the points chart and a single set of bars in the grid-delta chart, with a notice: "Same driver selected for both slots."
- **Alt. 8a — Analyst changes the season selector instead of a driver selector:** System clears all three charts and repopulates the driver selectors with drivers from the newly selected season. Charts remain empty until both driver selectors are set.

### 6.4. Scenariusze wyjątkowe

- **Wyjątek 2a — database unavailable at application startup:** If the database file `fri.db` cannot be opened (missing, locked, or corrupted), the application displays a startup error dialog: "Database could not be loaded. Please check fri.db in the application directory." All tabs are disabled. The application does not proceed.
- **Wyjątek 6a — query fails during chart computation:** If a repository call throws an exception during step 6 (e.g. due to a corrupted database record), the system catches the error, displays an inline message in the chart area: "Data could not be loaded. Please restart the application.", and logs the exception. No partial chart is shown.
- **Wyjątek 3a — season exists but has no DriverStandings:** If a Season has Races and RaceResults but no DriverStanding records were seeded, the driver selectors cannot be populated. System displays: "Driver standings not available for this season." Chart area remains disabled.

---

## 7. Diagram aktywności dla przypadku użycia

### 7.1. Diagram

[TODO — insert UML Activity Diagram image for UC11 here. Source: `docs/FRI/activity_uc11.puml` (to be created). Must show: initial node, season selection → race check decision (alternative flow if empty), driver selector population, parallel computation fork (Driver A points, Driver B points, constructor standings), grid-delta computation, chart render, re-render on selector change, final node.]

---

## 8. Diagram stanu dla klasy

### 8.1. Wybrana klasa

**Klasa:** `Driver` — atrybut `careerStatus` (typ: `CareerStatusEnum`).

Uzasadnienie: A Driver's career status changes meaningfully over time across well-defined states with identifiable triggers. The transitions are non-trivial (bidirectional between ACTIVE and RESERVE, rare comeback from RETIRED) and the state diagram revealed a new required attribute (`statusChangedDate`) not visible in the static model.

### 8.2. Diagram

[TODO — insert UML State Machine Diagram image here. Source: `docs/FRI/state_driver.puml` (to be created). Must show: initial pseudostate, three states (ACTIVE, RESERVE, RETIRED), all six transitions with triggers and entry actions, final state.]

**Stany:**

| Stan | Znaczenie |
|---|---|
| `ACTIVE` | Holds a competitive race seat; competes in Grand Prix sessions |
| `RESERVE` | Under contract but not holding a race seat; may do practice sessions |
| `RETIRED` | No active contract; career ended |

**Przejścia:**

| Z | Do | Wyzwalacz | Akcja |
|---|---|---|---|
| `[*]` | ACTIVE | Signs first race contract | `statusChangedDate = contractStart` |
| ACTIVE | RESERVE | Loses race seat; contract continues | `statusChangedDate = today` |
| ACTIVE | RETIRED | Announces retirement | `statusChangedDate = today` |
| RESERVE | ACTIVE | Promoted to race seat (e.g. replacement driver) | `statusChangedDate = today` |
| RESERVE | RETIRED | Contract expires; does not return | `statusChangedDate = today` |
| RETIRED | ACTIVE | Comeback (rare) | `statusChangedDate = today` |

---

## 9. Projekt GUI

### 9.1. Mapa nawigacji

[TODO — insert navigation map / sitemap diagram showing all 5 tabs and the navigation flows between them (e.g. clicking a driver in Analytics navigates to Drivers tab). Source: to be created.]

### 9.2. Makiety ekranów (wireframes / mockupy)

Interactive HTML prototype: `docs/FRI/ui_mockup.html`

**Ekran 1 – Drivers tab:**
Left panel: scrollable driver list — `#number FirstName LastName`, nationality, team badge. Search filters by name or nationality in real time. Selected item has red left border. Right panel: red race number box, full name, metadata (nationality, debut year, current team). Stats row: total points, wins, podiums, fastest laps, titles, career years. Inner tabs: Race History (RaceResult table — race name, circuit, grid, finish/DNF, points, fastest lap badge), Qualifying (QualifyingResult table — Q1/Q2/Q3 times, position), Contracts (Contract table — team, from–to, salary, active/expired badge).

**M:N showcase:** Selecting a Driver shows all Races via `driver.getRaceResults()` — navigates the RaceResult association directly.

**Ekran 2 – Races tab:**
Left panel: race list — `Round N · Race Name`, date, country flag. Right panel: race name, circuit info, stats row (starters, DNFs, fastest lap holder). Inner tabs: Results (RaceResult table ordered by finish position — position, driver name, team, grid, points, FL badge, DNF reason), Qualifying (QualifyingResult table ordered by position — position, driver, Q1/Q2/Q3 times).

**M:N showcase:** Selecting a Race shows all Drivers via `race.getRaceResults()` — navigates the RaceResult association directly.

**Ekran 3 – Seasons tab:**
Season dropdown at top. Two-column layout: Driver Championship table (position, driver name, team, points, wins) + Constructor Championship table (position, team, engine, points, wins). Race calendar below — pill cards per round showing round number, date, race name, circuit, winner.

**Ekran 4 – Teams tab:**
Left panel: team list with colour badge, name, nationality, founding year. Right panel: team name, nationality, engine supplier. Stats row (championship position, points, wins). Active drivers section (names clickable — navigates to Drivers tab). Contract history table (driver, season range, salary).

**Ekran 5 – Analytics tab (UC11):**
Controls row: season selector, Driver A selector, Driver B selector. Chart area: Points Progression (line chart, cumulative points per round, both drivers overlaid), Grid→Finish Delta (grouped bar chart, one bar per driver per round — positive = gained positions), Constructor Standings (horizontal bar chart, all teams in season ordered by total points).

---

## 10. Omówienie decyzji projektowych i skutków analizy dynamicznej

### 10.1. Kluczowe decyzje architektoniczne

- **Monolith (Java SE):** Single JVM process hosting both persistence and UI. Appropriate for a single-user desktop analytics tool with no concurrency requirements.
- **JavaFX for UI:** Native Java UI framework — no browser runtime required, tight integration with domain objects via bindings and ObservableLists.
- **Maven as build tool:** Standard dependency management for Hibernate and JavaFX; reproducible builds via `pom.xml`.
- **Repository pattern over direct Session use:** Controllers never touch Hibernate Session directly. All data access goes through typed repository classes extending `BaseRepository<T>`. Separates persistence concerns from UI logic and makes query design explicit.

### 10.2. Decyzje dotyczące modelu danych

- **Hibernate 6 + SQLite:** Single embedded `fri.db` file — no server process, no installation, data persists between runs automatically. `hibernate-community-dialects` provides the SQLiteDialect.
- **Schema auto-generated:** `hbm2ddl.auto=update` — Hibernate generates and maintains DDL from JPA annotations. No hand-written SQL schema.
- **No ObjectPlus:** Hibernate replaces all extent management and persistence. Domain classes are plain JPA entities.
- **Seed data on first run:** `SeedData.java` detects an empty database and populates it programmatically via the repository layer in dependency order: Seasons → EngineSuppliers → Circuits → Teams → Cars → Drivers → Races → Sectors → RaceResults → PitStops → QualifyingResults → Contracts → DriverStandings → ConstructorStandings.
- **Contract as a bag (List, not Set):** The same (Driver, Team) pair is explicitly allowed multiple times — a driver may return to a team in a later era. Uniqueness is not enforced at the collection level.
- **FullName as `@Embedded`:** Always loaded with the Driver — no separate query, no join. Correct modelling of a complex attribute with no independent identity.

### 10.3. Analiza dynamiczna – wnioski

Drawing the activity diagram for UC11 and the state diagram for Driver revealed two additions not visible in the static model:

| Odkrycie | Klasa | Zmiana | Źródło |
|---|---|---|---|
| Every career status transition has a meaningful date (retirement date, comeback date, etc.) — invisible in the static model | `Driver` | Added `statusChangedDate : LocalDate` (optional attribute) | State diagram |
| Computing points progression requires fetching a driver's RaceResults filtered to a specific season and ordered by round — not expressible as a simple association traversal | `RaceResultRepository` | Added `findByDriverAndSeason(Driver, Season)` query method | Activity diagram |

Both changes are reflected in §5 (design diagram additions) and §6 (UC scenario step 6).

### 10.4. Kompromisy i alternatywy

- **SQLite vs PostgreSQL:** PostgreSQL was considered for its advanced query capabilities and stricter type system. SQLite was chosen because the application is single-user, desktop-only, and requires zero server infrastructure — the entire database is a single file distributed with the project. The trade-off is no concurrent write access, which is irrelevant for this use case.

- **Hibernate vs ObjectPlus (university persistence infrastructure):** ObjectPlus provides in-memory extent tracking and Java serialisation to a flat file. It was rejected for the FRi project because it cannot express the relational queries required by the UI (e.g. fetching all RaceResults for a driver filtered by season and ordered by round). Hibernate provides a full ORM with JPQL querying, bidirectional association mapping, and automatic schema generation — at the cost of additional configuration and dependency weight.

- **CSV persistence vs relational database:** An earlier design iteration considered CSV files as the persistence layer (one file per entity type, loaded at startup). This was rejected because it cannot enforce referential integrity, makes relational queries expensive (full-scan joins in Java), and scales poorly as the dataset grows. A relational database with Hibernate is strictly superior for this domain.

- **JavaFX vs a web-based UI (e.g. Spring Boot + browser frontend):** A web UI would allow access from any browser but introduces a server process, REST API layer, and frontend build tooling — significant overhead for a single-user desktop tool. JavaFX integrates natively with Java, allows direct binding between domain objects and UI components, and produces a self-contained executable. The trade-off is that JavaFX has a steeper initial setup curve and is desktop-only.

- **Session-per-operation vs session-per-screen (Hibernate session lifecycle):** Session-per-screen would allow lazy loading throughout a tab's lifetime but requires controllers to manage session open/close and handle detached entity exceptions. Session-per-operation (open, query, close inside every repository method) is safer, simpler to reason about, and eliminates the risk of a LazyInitializationException reaching the UI layer. The performance cost of repeated session opens is negligible for SQLite at this data scale.

### 10.5. Wnioski końcowe

The analysis and design phase of FRi — Formula Race Intelligence has produced a complete and internally consistent specification ready for implementation. The domain model covers 15 classes and 12 business relations, all fully typed, validated, and translated to Java equivalents. The use case scope is defined across 11 use cases, with UC11 (Compare Driver Performance) analysed in full depth — scenario, alternative flows, exception flows, activity structure, and state lifecycle for the Driver class.

The dynamic analysis phase added two concrete artefacts to the design that were not visible in the static model: the `statusChangedDate` attribute on Driver (discovered via the state diagram) and the `findByDriverAndSeason` repository query (discovered via the activity diagram). Both are incorporated into the design class diagram and implementation plan.

The GUI design is approved and prototyped. The technology stack is locked: Java SE, JavaFX, Maven, Hibernate 6, SQLite. All architectural decisions are documented with rationale and trade-off analysis.

Remaining before implementation begins: UML diagram images (analytical class, design class, activity, state, use case, navigation map) must be produced and inserted into this document. Once diagrams are in place the documentation is complete and implementation can proceed in the order defined in the implementation plan.
