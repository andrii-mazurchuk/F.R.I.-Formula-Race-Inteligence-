# FRi — Formula Race Intelligence: Project Documentation
**MAS Final Project** | Andrii Mazurchuk | s28436
**Domain:** Formula 1 race management and analytics

> Fill every `[TODO]` section before implementation begins. No code is written until this document is complete and signed off.

---

## DOCUMENTATION CHECKLIST (§4.1.12)

- [ ] 1. User requirements — "historyjka" (§4.1.2)
- [ ] 2. Use case diagrams — functional requirements (§4.1.3)
- [ ] 3. Non-functional requirements list (§4.1.3)
- [ ] 4. Analytical class diagram (§4.1.4)
- [ ] 5. Design / implementation class diagram (§4.1.9)
- [ ] 6. Non-trivial use case scenario — bulleted text (§4.1.5)
- [ ] 7. Activity diagram for the selected use case (§4.1.7)
- [ ] 8. State diagram for a specific class (§4.1.7)
- [ ] 9. GUI design — based on selected use case (§4.1.6)
- [ ] 10. Design decisions + dynamic analysis consequences (§4.1.8)

---

## 1. USER REQUIREMENTS (Historyjka)

> Narrative of what the user needs, written as bullet points from the user's perspective (§4.1.2).
> Domain-focused, not technical. Each bullet is a user need, not a system feature.

[TODO — review, expand, and finalise the draft below into a coherent narrative]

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

## 2. FUNCTIONAL REQUIREMENTS — USE CASES

> Required: use case diagrams (§4.1.3). At least one non-trivial UC that references another UC.

### 2.1 Actors

| Actor | Description |
|---|---|
| Analyst | Primary user — browses, queries, and compares F1 data |

### 2.2 Use Case List

| ID | Use Case | Actor | Extends / Includes |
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

### 2.3 Selected Non-Trivial Use Case

**Selected UC:** UC11 — Compare Driver Performance (**confirmed**)

**Why non-trivial:** Includes UC01 (Browse Drivers) for driver selection, uses UC02 data (race history) for chart computation, and produces derived aggregates across M:N associations (Driver × Race via RaceResult). Contains an alternative flow for seasons with no race data.

---

## 3. NON-FUNCTIONAL REQUIREMENTS

> Required: bulleted list (§4.1.3).

- **Persistence:** All data is stored in a SQLite database (`fri.db`). Hibernate 6 manages all ORM operations. Schema is auto-generated from JPA annotations on first run (`hbm2ddl.auto=update`). Sample data is seeded programmatically on first run if the database is empty.
- **Language:** Java (SE).
- **GUI framework:** JavaFX.
- **Build tool:** Maven.
- **Performance:** Application startup (CSV load for all entities) must complete in under 5 seconds on a modern machine.
- **Data integrity:** All cross-object associations are maintained bidirectionally in memory. The CSV loader enforces referential load order.
- **Usability:** GUI follows the tab-based layout defined in `docs/FRI/ui_mockup.html`. Selecting an item in a list panel must immediately update the detail panel without additional user action.
- **Readability:** All diagrams must be legible at A4 / 100% zoom. Strict UML notation throughout.
- **No relational database:** ORM/Hibernate/SQL are out of scope.

---

## 4. ANALYTICAL CLASS DIAGRAM

> Required: error-free; basis for the design diagram (§4.1.4).
> Source file: `docs/FRI/domain_model.puml`

### 4.1 Class Inventory (15 classes)

| # | Class | Kind |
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

### 4.2 Relation Inventory (12 relations)

| ID | Relation | Type | Multiplicity |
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

## 5. BUSINESS DOMAIN & CONSTRAINTS

> Define every attribute type, validation rule, cross-field constraint, and business invariant here before implementation.

### 5.1 FullName

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `firstName` | `String` | Required | Not blank |
| `lastName` | `String` | Required | Not blank |
| `middleNames` | `List<String>` | Repeating / non-unique | May be empty; each element not blank; unmodifiable getter |
| `nickname` | `String` | Optional | `Optional<String>` getter; backing field nullable |

**Business rules:**
- FullName is constructed once by the Driver constructor and never reassigned.

---

### 5.2 Driver

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `raceNumber` | `int` | Required | 1–99; unique across all Driver instances |
| `nationality` | `String` | Required | Not blank |
| `debutYear` | `int` | Required | 1950 ≤ debutYear ≤ current year |
| `careerStatus` | `CareerStatusEnum` | Required | One of: `ACTIVE`, `RESERVE`, `RETIRED` |
| `statusChangedDate` | `LocalDate` | Optional | Date of last career status change; `Optional<LocalDate>` getter |
| `championshipYears` | `TreeSet<Integer>` | Repeating / unique | Each year ≥ debutYear; unmodifiable getter |
| `firstPodium` | `LocalDate` | Optional | If present: year ≥ debutYear |
| `maxRaceNumber` | `static int` | Class attribute | Default 99; setter checks no existing driver exceeds new max |

**Derived:**
- `getCareerLengthYears()` → `currentYear − debutYear`
- `getTotalPoints()` → sum of `RaceResult.pointsScored` for this driver
- `static findChampions()` → all drivers with non-empty `championshipYears`

**Cross-field constraints:**
- `firstPodium` year must not precede `debutYear` — validated in `setFirstPodium()`.
- Each entry in `championshipYears` must be ≥ `debutYear` — validated in `addChampionshipYear()`.
- `raceNumber` uniqueness — validated against full Driver extent in `setRaceNumber()`.

**Business rules:**
- `careerStatus` changes over a driver's career: `ACTIVE → RESERVE → RETIRED` (see state diagram, §8.3).
- `static maxRaceNumber` setter must reject values lower than any currently assigned race number.

---

### 5.3 Team

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `name` | `String` | Required | Not blank; unique across Team extent |
| `nationality` | `String` | Required | Not blank |
| `foundedYear` | `int` | Required | 1900 ≤ foundedYear ≤ current year |
| `budgetUSD` | `Double` | Optional | If present: > 0 |

**Business rules:**
- A team is powered by exactly one EngineSupplier (R11).
- A team owns at least one Car (R8 composition).

---

### 5.4 Car (Composition part of Team)

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `carNumber` | `int` | Required | > 0 |
| `model` | `String` | Required | Not blank |
| `engineSpec` | `String` | Optional | `Optional<String>` getter |

**Business rules:**
- Car cannot exist without its owning Team.

---

### 5.5 EngineSupplier

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `name` | `String` | Required | Not blank; unique across extent |
| `nationality` | `String` | Required | Not blank |

---

### 5.6 Season

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `year` | `int` | Required | 1950 ≤ year ≤ 2100; unique across Season extent |

**Business rules:**
- A Season contains at least one Race.

---

### 5.7 Race

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `name` | `String` | Required | Not blank |
| `date` | `LocalDate` | Required | `date.getYear()` must equal parent `Season.year` |
| `totalLaps` | `int` | Required | > 0 |
| `round` | `int` | Required | ≥ 1; unique within its Season |

**Business rules:**
- `round` is unique per Season — enforced when a Race is added to a Season.

---

### 5.8 Circuit

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `name` | `String` | Required | Not blank; unique across Circuit extent |
| `country` | `String` | Required | Not blank |
| `lengthKm` | `double` | Required | > 0 |

**Business rules:**
- A Circuit owns at least 3 Sectors (R9 composition — minimum by F1 domain rule).

---

### 5.9 Sector (Composition part of Circuit)

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `sectorNumber` | `int` | Required | ≥ 1; unique within its Circuit |
| `lengthKm` | `double` | Required | > 0 |
| `type` | `String` | Required | Not blank (e.g. "High-speed", "Technical", "Mixed") |

**Business rules:**
- `sectorNumber` is unique within a given Circuit.
- Sector cannot exist without its owning Circuit.

---

### 5.10 RaceResult (Association class: Driver × Race)

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `startingGrid` | `int` | Required | ≥ 1 |
| `finishPosition` | `Integer` | Optional | If present: ≥ 1; mutually exclusive with `dnfReason` |
| `pointsScored` | `int` | Required | ≥ 0 |
| `fastestLap` | `boolean` | Required | — |
| `dnfReason` | `String` | Optional | If present: not blank; mutually exclusive with `finishPosition` |

**Business rules:**
- `finishPosition` and `dnfReason` are mutually exclusive: `setFinishPosition()` clears `dnfReason`; `setDnfReason()` clears `finishPosition`.
- At most one RaceResult per (Driver, Race) pair.
- At most one RaceResult per Race may have `fastestLap = true`.
- A Race's RaceResults are returned ordered by `finishPosition` ascending (DNFs last).

---

### 5.11 QualifyingResult (Association class: Driver × Race)

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `q1Time` | `Duration` | Optional | If present: > 0 |
| `q2Time` | `Duration` | Optional | If present: > 0; requires q1Time |
| `q3Time` | `Duration` | Optional | If present: > 0; requires q2Time |
| `finalPosition` | `int` | Required | ≥ 1; unique within a Race's qualifying results |

**Business rules:**
- At most one QualifyingResult per (Driver, Race) pair.

---

### 5.12 Contract (Association class: Driver × Team — Bag)

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `startSeason` | `int` | Required | ≥ 1950 |
| `endSeason` | `Integer` | Optional | If present: ≥ `startSeason` |
| `annualSalaryUSD` | `long` | Required | > 0 |

**Derived:** `isActive()` → `endSeason == null || endSeason >= currentYear`

**Business rules:**
- The same (Driver, Team) pair may appear multiple times — a driver may return to a team in a later era.
- Stored as `List<Contract>` on both sides — no uniqueness enforcement.

---

### 5.13 DriverStanding (Association class: Driver × Season)

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `totalPoints` | `int` | Required | ≥ 0; may only increase (additive) |
| `finalPosition` | `int` | Required | ≥ 1; unique within a Season's driver standings |
| `wins` | `int` | Required | ≥ 0 |

**Business rules:**
- No direct `setTotalPoints()` setter — only `addPoints(int delta)` where delta ≥ 0.
- At most one DriverStanding per (Driver, Season) pair.

---

### 5.14 ConstructorStanding (Association class: Team × Season)

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `totalPoints` | `int` | Required | ≥ 0 |
| `finalPosition` | `int` | Required | ≥ 1; unique within a Season's constructor standings |
| `wins` | `int` | Required | ≥ 0 |

**Business rules:**
- At most one ConstructorStanding per (Team, Season) pair.

---

### 5.15 PitStop (Composition part of RaceResult)

| Attribute | Type | Required? | Validation |
|---|---|---|---|
| `lap` | `int` | Required | ≥ 1; ≤ `Race.totalLaps`; unique within its RaceResult |
| `durationSeconds` | `double` | Required | > 0 |
| `tireCompound` | `String` | Required | One of: "Soft", "Medium", "Hard", "Intermediate", "Wet" |

**Business rules:**
- PitStop cannot exist without its owning RaceResult.
- `lap` is unique within a given RaceResult.

---

### 5.16 Cross-Class Business Rules Summary

| Rule | Classes | Enforcement point |
|---|---|---|
| Unique raceNumber across all Drivers | Driver | `Driver.setRaceNumber()` — checks extent |
| Unique team name across all Teams | Team | `Team.setName()` — checks extent |
| Unique season year | Season | `Season.setYear()` — checks extent |
| Unique round within a Season | Race, Season | `Season.addRace()` |
| Unique finalPosition within Season (DriverStanding) | DriverStanding, Season | link method |
| Unique finishPosition within Race (RaceResult) | RaceResult, Race | link method |
| Unique fastest lap per Race | RaceResult, Race | `RaceResult.setFastestLap()` |
| finishPosition XOR dnfReason | RaceResult | cross-nulling in setters |
| totalPoints only increases | DriverStanding | `addPoints(int)` — no direct setter |
| Contract bag — same pair allowed multiple times | Contract | `List<Contract>` on both sides |
| maxRaceNumber static cap | Driver | `Driver.setMaxRaceNumber()` — checks all instances |
| PitStop.lap ≤ Race.totalLaps | PitStop, Race | `PitStop.setLap()` — navigates to Race via RaceResult |
| Race.date.year == Season.year | Race, Season | `Race.setDate()` or `Season.addRace()` |

---

## 6. DESIGN / IMPLEMENTATION CLASS DIAGRAM

> Required: analytical diagram with all UML constructs replaced by Java equivalents (§4.1.9).

### 6.1 UML → Java Translation Decisions

| UML Construct | Java Implementation | Rationale |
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
| `finishPosition` XOR `dnfReason` | Two nullable fields; cross-nulling in setters | Explicit invariant in both setters |

### 6.2 Dynamic Analysis Additions

| Addition | Class | Source |
|---|---|---|
| `statusChangedDate : LocalDate` (optional attribute) | `Driver` | State diagram — every transition has a meaningful date |
| `findByDriverAndSeason(Driver, Season)` query method | `RaceResultRepository` | Activity diagram — points progression requires filtered, ordered fetch |

---

## 7. DESIGN DECISIONS

> Required: explain implementation choices for each major construct (§4.1.8).

### 7.1 Persistence

- **ORM:** Hibernate 6 with `hibernate-community-dialects` (SQLiteDialect).
- **Database:** SQLite — single `fri.db` file in the project root. Persists between runs automatically.
- **Schema:** Hibernate auto-generates DDL from JPA annotations (`@Entity`, `@Table`, `@Column`, etc.) on every startup via `hbm2ddl.auto=update`.
- **Session management:** `HibernateUtil` holds a `SessionFactory` singleton — opened once at startup, closed on JVM shutdown.
- **Seed data:** On first run (empty DB), `SeedData.java` creates and persists sample entities through the repository layer in dependency order.
- **No ObjectPlus:** Hibernate replaces all extent management and persistence. Domain classes are plain JPA entities with no university-infrastructure base class.

### 7.2 Association Implementation

| Relation | Side A stores | Side B stores | Linked by |
|---|---|---|---|
| R1 Driver–Race (RaceResult) | `List<RaceResult>` | `List<RaceResult>` | `RaceResult` constructor — links both sides |
| R2 Driver–Race (QualifyingResult) | `List<QualifyingResult>` | `List<QualifyingResult>` | `QualifyingResult` constructor |
| R3 Driver–Team (Contract, bag) | `List<Contract>` | `List<Contract>` | `Contract` constructor |
| R4 Driver–Season (DriverStanding) | `List<DriverStanding>` | `List<DriverStanding>` | `DriverStanding` constructor |
| R5 Team–Season (ConstructorStanding) | `List<ConstructorStanding>` | `List<ConstructorStanding>` | `ConstructorStanding` constructor |
| R6 Season–Race | `List<Race>` | `Season` ref | `Season.addRace()` — links both sides |
| R7 Race–Circuit | `Circuit` ref | `List<Race>` | `Race.setCircuit()` — links both sides |
| R8 Team–Car (composition) | `List<Car>` | `Team` ref | `Car` constructor takes Team |
| R9 Circuit–Sector (composition) | `List<Sector>` | `Circuit` ref | `Sector` constructor takes Circuit |
| R10 RaceResult–PitStop (composition) | `List<PitStop>` | `RaceResult` ref | `PitStop` constructor takes RaceResult |
| R11 Team–EngineSupplier | `EngineSupplier` ref | `List<Team>` | `Team.setEngineSupplier()` — links both sides |
| R12 Driver–FullName (composition) | `FullName` field | — | `Driver` constructor constructs FullName |

### 7.3 Attribute Type Conventions

| Pattern | Decision |
|---|---|
| Optional field | `Optional<T>` getter; raw nullable backing field |
| Repeating + unique | `TreeSet<T>`; `Collections.unmodifiableNavigableSet()` getter |
| Repeating + non-unique | `ArrayList<T>`; `Collections.unmodifiableList()` getter |
| Derived | Pure method; no backing field |
| Class/static | `private static` field; static getter; static setter validates against existing instances |

---

## 8. SELECTED USE CASE — DEEP ANALYSIS

> Required: one non-trivial UC — scenario (text) + activity diagram + state diagram for one class (§4.1.5–4.1.7).

**Selected UC:** UC11 — Compare Driver Performance (**confirmed**)
**State diagram class:** Driver — `careerStatus` lifecycle (**confirmed**)

### 8.1 Use Case Scenario (Natural Language — Bulleted)

**Precondition:** Application running; at least one Season with Races and RaceResults loaded.

**Main flow:**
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

**Alternative flow — season has no races:**
- At step 3: system detects no Races for the selected Season, displays "No race data for this season", disables driver selectors and chart area.

**[TODO — add any further alternative flows discovered during activity diagram design]**

### 8.2 Activity Diagram

Source: `docs/FRI/activity_uc11.puml`

Key activities modelled:
- Select season → check for races (alternative flow if empty)
- Populate driver selectors from DriverStandings in that season
- Parallel computation: cumulative points per round (Driver A), cumulative points per round (Driver B), constructor standings aggregation
- Grid-to-finish delta computed per driver per round (DNF = 0 delta)
- Render three charts; re-render on driver selector change

### 8.3 State Diagram — Driver

Source: `docs/FRI/state_driver.puml`

**States:**

| State | Meaning |
|---|---|
| `ACTIVE` | Holds a competitive race seat; competes in Grand Prix sessions |
| `RESERVE` | Under contract but not holding a race seat; may do practice sessions |
| `RETIRED` | No active contract; career ended |

**Transitions:**

| From | To | Trigger | Action |
|---|---|---|---|
| `[*]` | ACTIVE | Signs first race contract | `statusChangedDate = contractStart` |
| ACTIVE | RESERVE | Loses race seat; contract continues | `statusChangedDate = today` |
| ACTIVE | RETIRED | Announces retirement | `statusChangedDate = today` |
| RESERVE | ACTIVE | Promoted to race seat (e.g. replacement) | `statusChangedDate = today` |
| RESERVE | RETIRED | Contract expires; does not return | `statusChangedDate = today` |
| RETIRED | ACTIVE | Comeback (rare) | `statusChangedDate = today` |

### 8.4 Dynamic Analysis Consequences

New additions to the domain model discovered while drawing the activity and state diagrams:

| Discovery | Class | Change | Source |
|---|---|---|---|
| Every career status transition has a meaningful date (retirement date, comeback date, etc.) — invisible in the static model but obvious in the state diagram | `Driver` | Add `statusChangedDate : LocalDate` (optional) | State diagram |
| Computing points progression requires fetching a driver's RaceResults filtered to a specific season and ordered by round — not expressible as a simple association traversal | `RaceResultRepository` | Add `findByDriverAndSeason(Driver, Season)` query method | Activity diagram |

Both changes are already reflected: `statusChangedDate` is in the domain model and Driver constraint table; the repository query is noted in the implementation order.

---

## 9. GUI DESIGN

> Required: based on selected UC; must demonstrate M:N association interaction (§4.1.6, §4.2.4).
> Reference: `docs/FRI/ui_mockup.html` — approved interactive prototype.

### 9.1 Tab Structure

| Tab | Left panel | Right panel | M:N demo? |
|---|---|---|---|
| Drivers | Searchable driver list | Stats card + inner tabs: Race History, Qualifying, Contracts | **YES** — Driver → Race History uses `driver.getRaceResults()` |
| Races | Race list by season | Results grid + Qualifying grid | **YES** — Race → Results uses `race.getRaceResults()` |
| Seasons | Season dropdown | Driver standings + Constructor standings + race calendar | No |
| Teams | Team list | Active drivers, car list, contract history | No |
| Analytics | Season + Driver A/B selectors | Points progression, grid-delta, constructor bar charts | UC11 showcase |

### 9.2 Mandatory M:N Requirement (§4.2.4)

The GUI must show interaction between two classes connected by a "many" association, navigated via the defined association (not a query or extent filter):

- **Drivers tab → Race History:** Select a Driver → detail shows all Races via `driver.getRaceResults()`.
- **Races tab → Results:** Select a Race → detail shows all Drivers via `race.getRaceResults()`.

Both examples navigate the pre-defined `RaceResult` association bidirectionally.

### 9.3 Screen Descriptions

**Drivers tab:**
- Left: scrollable driver list — `#number FirstName LastName`, nationality, team badge. Search filters by name or nationality in real time. Selected item has red left border.
- Right: red number box, full name, metadata (nationality, debut year, team). Stats row: total points, wins, podiums, fastest laps, titles, career years.
- Inner tabs: Race History (RaceResult table — race name, circuit, grid, finish/DNF, points, FL badge), Qualifying (QualifyingResult table — Q1/Q2/Q3 times, position), Contracts (Contract table — team, from–to, salary, active/expired badge).

**Races tab:**
- Left: race list — `Round N · Race Name`, date, country.
- Right: race name, circuit info, stats row (starters, DNFs, fastest lap holder). Inner tabs: Results (RaceResult table ordered by finish position), Qualifying (QualifyingResult table by position).

**Seasons tab:**
- Season dropdown at top. Two-column grid: Driver Championship table + Constructor Championship table. Race calendar — pill cards per round showing round number, date, race name, circuit, winner.

**Teams tab:**
- Left: team list with colour badge, name, nationality, founding year.
- Right: team name, nationality, engine supplier. Stats row (championship position, points, wins). Active drivers (clickable — navigates to Drivers tab). Contract history table.

**Analytics tab (UC11):**
- Controls: season selector, Driver A selector, Driver B selector.
- Charts: Points Progression (line, cumulative, both drivers), Grid→Finish Delta (bar, one per round per driver), Constructor Standings (horizontal bar, all teams).

---

## 10. IMPLEMENTATION PLAN

### 10.1 Tech Stack (final status)

| Concern | Decision | Status |
|---|---|---|
| Language | Java SE | Final |
| Root package | `src/fri/` | Final |
| UI framework | JavaFX | Final |
| Build tool | Maven | Final |
| ORM | Hibernate 6 + hibernate-community-dialects | Final |
| Database | SQLite (`fri.db`) | Final |
| Repository pattern | Generic `BaseRepository<T>` + specific subclasses | Final |
| Seed data | Programmatic via `SeedData.java` on first run | Final |

### 10.2 Implementation Order

1. **Project setup:** Maven `pom.xml`, Hibernate dependencies, `hibernate.cfg.xml`, `HibernateUtil.java`
2. **Model — independent entities:** `FullName`, `EngineSupplier`, `Season` (no foreign keys)
3. **Model — entities with dependencies:** `Circuit`, `Team` (→ EngineSupplier), `Driver` (→ FullName)
4. **Model — composition parts:** `Sector` (→ Circuit), `Car` (→ Team)
5. **Model — event entity:** `Race` (→ Season, Circuit)
6. **Model — association classes:** `RaceResult` (→ Driver, Race), `QualifyingResult`, `Contract`, `DriverStanding`, `ConstructorStanding`
7. **Model — composition part of association class:** `PitStop` (→ RaceResult)
8. **Repository layer:** `BaseRepository<T>`, then one specific repository per entity (Driver, Team, Season, Race, Circuit, RaceResult, QualifyingResult, Contract, DriverStanding, ConstructorStanding)
9. **Seed data:** `SeedData.java` — creates sample entities via repositories in dependency order
10. **UI:** `HibernateUtil` init in `Main.java`, then JavaFX controllers (Drivers, Races, Seasons, Teams, Analytics)
11. **Wire up:** connect controllers to repositories; test M:N navigation in Drivers and Races tabs

### 10.3 Remaining Documentation TODOs

All architectural decisions are locked. Only documentation content remains:

| Item | Section | What to do |
|---|---|---|
| User story | §1 | Review draft and finalise the narrative |
| Activity diagram | §8.2 | Draw UML activity diagram for UC11; save as `docs/FRI/activity_uc11.png` |
| State diagram | §8.3 | Draw UML state diagram for Driver; save as `docs/FRI/state_driver.png` |
| Dynamic analysis consequences | §8.4 | Fill table after diagrams are drawn |
| Design class diagram | §6.2 | Add any diagram-driven additions to the translation table |

---

## 11. GRADING CRITERIA REFERENCE

### Documentation (100 pts total)

| Criterion | Max pts | Template section |
|---|---|---|
| Business domain complexity | 10 | §1, §5 |
| Use case documentation (scenario + diagram) | 10 | §2, §8.1, §8.2 |
| Design class diagram correctness and complexity | 35 | §6 |
| Activity diagram correctness and complexity | 10 | §8.2 |
| State diagram correctness and complexity | 10 | §8.3 |
| GUI design | 10 | §9 |
| Design decisions discussion | 10 | §7 |
| Document readability and organisation | 5 | All |
| **Total** | **100** | |

### Implementation (100 pts total)

| Criterion | Max pts |
|---|---|
| Functionality scope and correctness | 20 |
| OOP construct scope and correctness | 25 |
| Code quality (naming, structure, API comments) | 5 |
| Elegance of implementation | 15 |
| Persistence implementation | 10 |
| GUI implementation + usability | 20 |
| Project presentation | 5 |
| **Total** | **100** |
