# FRi — Implementation Strategies

Pre-implementation reference. Each strategy is derived from the data model, use cases, and UI behaviour defined in `template.md` and `FRI_Architecture.md`. Design every open question here before writing a single repository method or controller.

> **Convention:** `[DEFINED]` = locked decision, carry it into code as-is. `[OPEN]` = must be resolved before the relevant implementation phase begins.

---

## 1. N+1 / DB Fetch Design

**Why it matters here:** Every list panel in the UI (driver list, race list, team list) loads a collection. Every detail panel triggered by a click navigates associations — often multiple levels deep (Driver → RaceResult → Race → Circuit). Without explicit fetch planning each click fires a separate query per row.

### Defined

- `RaceResultRepository.findByDriverAndSeason(Driver, Season)` is the one explicitly required query, derived from the UC11 activity diagram. It fetches RaceResults filtered to a season and ordered by round.

### Open

Design the following table before writing any repository method. For each screen interaction, identify the root fetch, all associations traversed in the controller, and the strategy (JOIN FETCH, `@EntityGraph`, or explicit second query).

| Screen | Trigger | Root fetch | Associations traversed | Strategy |
|---|---|---|---|---|
| Drivers tab — list load | App start / tab open | All Drivers | FullName (always needed for display) | [TODO] |
| Drivers tab — select driver | Click in list | Single Driver | RaceResults → Race → Circuit; QualifyingResults → Race; Contracts → Team | [TODO] |
| Races tab — list load | Season filter change | Races by Season | Circuit (name + country needed for list display) | [TODO] |
| Races tab — select race | Click in list | Single Race | RaceResults → Driver → FullName; QualifyingResults → Driver → FullName | [TODO] |
| Seasons tab — load | Season dropdown change | Single Season | DriverStandings → Driver → FullName; ConstructorStandings → Team; Races → Circuit | [TODO] |
| Teams tab — list load | App start / tab open | All Teams | EngineSupplier (needed for list display) | [TODO] |
| Teams tab — select team | Click in list | Single Team | Contracts → Driver → FullName; Cars | [TODO] |
| Analytics tab — season select | Dropdown change | Races by Season | DriverStandings → Driver (for populating driver selectors) | [TODO] |
| Analytics tab — compute charts | Driver A/B selected | RaceResults for Driver A + B in Season | Race (for round ordering); startingGrid, finishPosition, pointsScored | [TODO] |

**Allowed strategies:**
- `JOIN FETCH` in JPQL — preferred for single-entity detail loads where all associations are always needed.
- `@EntityGraph` on a repository method — preferred when the same entity is fetched with different association sets depending on context.
- Explicit second query — acceptable for large collections that are only needed conditionally (e.g. PitStops within a RaceResult — only shown if the user expands a row).

---

## 2. Lazy vs Eager Loading Decisions

**Why it matters here:** Hibernate defaults to `LAZY` for collections and `EAGER` for single-ended references. With a closed session, accessing a lazy collection throws `LazyInitializationException`. Declaring everything `EAGER` avoids that but causes unbounded fetching on list loads.

### Defined

Nothing is locked yet — fetch types are absent from the entity definitions in `template.md`.

### Open

Fill this table per association before annotating any `@OneToMany` / `@ManyToOne`. Base the decision on whether the association is always navigated immediately after the owning entity is loaded (→ EAGER or JOIN FETCH) or only conditionally (→ LAZY + explicit fetch in the relevant repository method).

| Relation | Association | Default Hibernate | Proposed | Justification |
|---|---|---|---|---|
| R1 Driver → RaceResults | `@OneToMany` | LAZY | [TODO] | Only needed in driver detail panel, not list |
| R1 Race → RaceResults | `@OneToMany` | LAZY | [TODO] | Only needed in race detail panel |
| R2 Driver → QualifyingResults | `@OneToMany` | LAZY | [TODO] | |
| R3 Driver → Contracts | `@OneToMany` | LAZY | [TODO] | |
| R4 Driver → DriverStandings | `@OneToMany` | LAZY | [TODO] | |
| R5 Team → ConstructorStandings | `@OneToMany` | LAZY | [TODO] | |
| R6 Season → Races | `@OneToMany` | LAZY | [TODO] | Needed immediately for season detail |
| R7 Race → Circuit | `@ManyToOne` | EAGER | [TODO] | Circuit name always shown with race |
| R8 Team → Cars | `@OneToMany` | LAZY | [TODO] | Only in team detail |
| R9 Circuit → Sectors | `@OneToMany` | LAZY | [TODO] | Only shown if circuit detail is expanded |
| R10 RaceResult → PitStops | `@OneToMany` | LAZY | [TODO] | Only if row is expanded |
| R11 Team → EngineSupplier | `@ManyToOne` | EAGER | [TODO] | Always shown in team list |
| R12 Driver → FullName | Composition (`@Embedded`) | n/a — always loaded | ALWAYS | Embedded, no separate query |

---

## 3. JavaFX ↔ Hibernate Threading

**Why it matters here:** JavaFX enforces a single UI thread (FX Application Thread). Hibernate Session calls block on I/O. Running a repository call directly in a controller event handler will freeze the UI. This is particularly visible for the Analytics tab which does multi-join aggregation.

### Defined

- Nothing locked yet.

### Open

**Policy to decide and document before writing any controller:**

1. **Which loads are async?** Decide per screen whether list loads and detail loads use `javafx.concurrent.Task<>` or whether SQLite is fast enough for synchronous calls on the FX thread for this project scale.
2. **Task pattern** — if async: confirm the standard wrapper (create `Task<T>` in controller, `setOnSucceeded` updates `ObservableList` on FX thread, `setOnFailed` shows error state).
3. **Session scope per Task** — a Hibernate Session must be opened and closed within the Task's `call()` method. It must never be passed back to the FX thread.
4. **Analytics tab** — UC11 computation (three chart datasets, multi-join) is the clearest candidate for async. Decide whether Driver A and Driver B point series are computed in parallel tasks or sequentially.

| Screen / operation | Sync or async? | Notes |
|---|---|---|
| Drivers tab — list load | [TODO] | |
| Drivers tab — detail load on click | [TODO] | |
| Races tab — list load | [TODO] | |
| Races tab — detail load on click | [TODO] | |
| Seasons tab — standings load | [TODO] | |
| Teams tab — list load | [TODO] | |
| Analytics tab — chart computation | [TODO] | Strongest candidate for async |

---

## 4. Session Lifecycle Policy

**Why it matters here:** Hibernate Session is not thread-safe and holds a first-level cache. The `SessionFactory` is thread-safe and long-lived. The policy for when a Session opens and closes determines whether detached-entity exceptions are possible and how stale data behaves.

### Defined

- `HibernateUtil` holds a `SessionFactory` singleton — opened once at startup, closed on JVM shutdown hook.
- `SeedData.java` runs in a single write transaction on first startup if the database is empty.

### Open

**Policy to decide:**

- **Session-per-operation** (open → use → close inside every repository method): simplest, safest, no detached-entity risk. Slight overhead from repeated session opens — negligible for SQLite at this scale. **Likely the right choice for this project.**
- **Session-per-screen** (open when a tab becomes active, close when another tab is selected): allows lazy loading throughout the tab's lifetime but requires the controller to manage session lifecycle — error-prone.

Decision and rationale should be written here before the repository layer is implemented. All repository methods must follow the same pattern.

---

## 5. Repository Query Catalog

**Why it matters here:** The `BaseRepository<T>` provides `save`, `findById`, `findAll`, `delete`. Every query beyond that must be explicitly designed here, derived from the UI use cases and screen descriptions, before any repository subclass is written.

### Defined

| Repository | Method | Source |
|---|---|---|
| `RaceResultRepository` | `findByDriverAndSeason(Driver d, Season s)` | UC11 activity diagram — points progression requires filtered, ordered fetch |

### Open

Walk every screen interaction from Strategy 1 and define the repository method it requires. Fill the table before implementing any repository subclass.

| Repository | Method signature | Returns | Used by |
|---|---|---|---|
| `DriverRepository` | [TODO] e.g. `findAll()` with FullName joined | `List<Driver>` | Drivers tab list load |
| `DriverRepository` | [TODO] e.g. `findByRaceNumber(int n)` | `Optional<Driver>` | — |
| `RaceRepository` | [TODO] e.g. `findBySeason(Season s)` | `List<Race>` | Races tab list load |
| `RaceRepository` | [TODO] e.g. `findBySeasonWithCircuit(Season s)` | `List<Race>` | Seasons tab calendar |
| `SeasonRepository` | [TODO] e.g. `findAll()` ordered by year desc | `List<Season>` | Season dropdowns |
| `TeamRepository` | [TODO] e.g. `findAllWithEngineSupplier()` | `List<Team>` | Teams tab list load |
| `RaceResultRepository` | `findByDriverAndSeason(Driver, Season)` | `List<RaceResult>` | UC11 chart computation |
| `RaceResultRepository` | [TODO] e.g. `findByRaceOrderedByFinish(Race r)` | `List<RaceResult>` | Races tab detail |
| `QualifyingResultRepository` | [TODO] e.g. `findByRaceOrderedByPosition(Race r)` | `List<QualifyingResult>` | Races tab qualifying grid |
| `ContractRepository` | [TODO] e.g. `findByDriver(Driver d)` | `List<Contract>` | Drivers tab contracts inner tab |
| `DriverStandingRepository` | [TODO] e.g. `findBySeason(Season s)` | `List<DriverStanding>` | Seasons tab standings |
| `ConstructorStandingRepository` | [TODO] e.g. `findBySeason(Season s)` | `List<ConstructorStanding>` | Seasons tab + UC11 constructor bar |

---

## 6. Transaction Boundary Map

**Why it matters here:** Read transactions and write transactions have different lifecycle requirements. Grouping reads under a single transaction avoids repeated auto-commit overhead. Write transactions must be scoped tightly — a transaction that spans multiple unrelated inserts can silently roll back all of them on failure.

### Defined

- `SeedData.java` runs as one write transaction per logical group (or one overall — to be decided). This is the only write path in the current scope. All other operations are read-only.

### Open

**Decisions required:**

1. **Read transaction policy** — open a read transaction per repository method call, or per controller action (one transaction for loading a full detail screen)? Per-method is simpler; per-action avoids a snapshot inconsistency if a screen loads multiple collections in sequence.
2. **Write transaction scope** — for seed data, decide between one monolithic transaction (all-or-nothing seed) vs per-entity-group transactions (partial seed survives partial failure). Document the choice and why.
3. **Error handling** — what happens when a transaction fails mid-seed? Does the app start with a partially seeded DB, crash, or detect and re-seed?

| Operation | Transaction scope | Read / Write | Decision |
|---|---|---|---|
| List load (any tab) | [TODO] per-method or per-screen | Read | [TODO] |
| Detail load on click | [TODO] | Read | [TODO] |
| UC11 chart computation | [TODO] | Read | [TODO] |
| Seed data — full run | [TODO] | Write | [TODO] |
