# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

---

## Project

**FRi — Formula Race Intelligence.** A JavaFX desktop analytics app for browsing and comparing Formula 1 data. PJATK MAS (Multi-Agent Systems) semester project by Andrii Mazurchuk (s28436).

Tech stack: Java 21, JavaFX, Maven, Hibernate 6 + SQLiteDialect, SQLite (`fri.db`).

---

## Commands

```bash
# Build
mvn compile

# Package (fat jar with JavaFX)
mvn package

# Run
mvn javafx:run

# Run tests (none exist yet)
mvn test
```

The project root package is `src/fri/` (not `org.example` — the placeholder `Main.java` is to be replaced).

---

## Architecture

### Layer map

```
Main.java
  └─ initialises HibernateUtil (SessionFactory singleton)
  └─ runs SeedData.java if database is empty
  └─ launches MainApp.java (JavaFX Application)

ui/
  MainApp.java          — primary stage, 5-tab layout
  DriversController     — Drivers tab
  RacesController       — Races tab
  SeasonsController     — Seasons tab
  TeamsController       — Teams tab
  AnalyticsController   — Analytics tab (UC11 — Compare Driver Performance)

repository/
  BaseRepository<T>     — generic save / findById / findAll / delete
  *Repository           — entity-specific JPQL queries (see §Repository queries)

model/                  — JPA entities + value object
util/
  HibernateUtil.java    — SessionFactory singleton (open at startup, close on JVM shutdown)
  SeedData.java         — programmatic seed in dependency order on first run
```

### Key model facts

- `FullName` is `@Embedded` inside `Driver` — always loaded, no join.
- `Car`, `Sector`, `PitStop` are composition parts; no standalone repositories for them — always accessed through owner.
- `Contract` uses `List` (bag), not `Set` — same (Driver, Team) pair allowed in multiple eras.
- `RaceResult` has an XOR invariant: exactly one of `finishPosition` or `dnfReason` must be set. Both setters cross-null the other field.
- `Driver.careerStatus` follows a `CareerStatusEnum` state machine: ACTIVE ↔ RESERVE → RETIRED (comeback RETIRED → ACTIVE is possible). Each transition sets `statusChangedDate`.

### Persistence rules

- `hbm2ddl.auto=update` — schema auto-generated from annotations; no hand-written DDL.
- Session lifecycle: **session-per-operation** — every repository method opens and closes its own Session. Never pass a Session to the FX thread.
- JavaFX controllers must use `javafx.concurrent.Task<>` for any Hibernate call. Session must open and close inside `Task.call()`.
- Database file: `fri.db` in project root.

### Repository query catalog (locked)

| Repository | Method | Purpose |
|---|---|---|
| `RaceResultRepository` | `findByDriverAndSeason(Driver, Season)` | UC11 points progression — filtered, ordered by round |

All other query methods (`findBySeason`, `findByRace`, `findByDriver`, etc.) must be added to the table in `docs/implementation_strategies.md` before being implemented.

### UI tab → M:N showcase

- **Drivers tab** — selecting a driver navigates `driver.getRaceResults()` (Driver → Race via RaceResult).
- **Races tab** — selecting a race navigates `race.getRaceResults()` (Race → Driver via RaceResult).

### UC11 — Compare Driver Performance (Analytics tab)

The non-trivial use case. Computes three charts for a selected season and two drivers:
1. Cumulative points progression (line chart, per round)
2. Grid→finish delta per race (bar chart; DNF = 0 delta)
3. Constructor standings (horizontal bar, all teams)

Alternative flows: season with no races disables selectors; driver with no results renders a flat zero line; same driver in both slots shows one line with a notice.

---

## Documentation

### Submission documents

| File | Role | Status |
|---|---|---|
| `docs/FRI_Documentation.md` | **Final submission document** (Polish, follows grading template structure). Contains: project overview, 11 use cases, non-functional requirements, 15-class + 12-relation inventory, full UC11 scenario with alternative/exception flows, Driver state machine, GUI design for all 5 tabs, design decisions. | Text complete; **6 UML diagram images still missing** (`[TODO]` markers) |
| `docs/dokumentacja_projektowa_przyklad_v7.md` | Blank PJATK grading template (Polish) | Reference only — no FRi content |

### Internal design references

| File | What it contains | Status |
|---|---|---|
| `docs/AIMS.md` | **The implementation standard.** Full rules for all 9 OOP relation patterns (R1–R9): when to use each, what classes/fields/methods to create, construction protocols, visibility rules, validation patterns, console output conventions. Read this before implementing any relation. Part I covers attribute types and constructors. Part II covers R1–R4. Part III covers visibility. Part IV covers R5–R9. | Complete — authoritative reference |
| `docs/RELATIONS.md` | **Approved design for all 9 relations in the FRi domain.** Maps each AIMS relation to the specific FRi classes that implement it. For each relation: what it represents, implementation status, which classes are involved, and full field/method design in plain text. Read this to know what to build for any given relation before touching code. | Complete — all 9 approved |
| `docs/DATA.md` | **Extended data catalogue.** Documents 4 additional entity classes beyond the base 15 (LapTime, WeatherSnapshot, GapData, TelemetryPoint): data source (FastF1/OpenF1), Java class skeleton, Hibernate wiring, updated seed order, and analytics each unlocks. None are part of the current submission model — implement after the base system is complete. | Complete — reference for future expansion |
| `docs/FRI_Architecture.md` | Internal tech reference: entity inventory, relation inventory, package structure, DB configuration, approved design decisions. | Complete |
| `docs/implementation_strategies.md` | Pre-implementation design: fetch strategy, lazy/eager loading, threading model, session lifecycle, query catalog, transaction boundaries. | **Nearly empty — must be filled before implementing any repository or controller** |
| `docs/template.md` | Old English working draft, superseded by FRI_Documentation.md | Reference only — useful for §5 business-domain detail (attribute tables for all 15 classes) |

### Prototypes and diagrams

| File | What it contains |
|---|---|
| `docs/ui_mockup.html` | Interactive HTML prototype of all 5 tabs — reference for UI layout |
| `docs/diagrams/entity_map.html` | Interactive Cytoscape.js entity diagram — all 19 entities (15 base + 4 from DATA.md) with fields visible inline, drag/zoom/pan, colour-coded edges by relation type. Use to visualise the model and understand associations. |

**Diagram TODOs in `FRI_Documentation.md`** (blocking submission):
- §2.2 — Use Case Diagram image
- §4.1 — Analytical Class Diagram image
- §5.1 — Design Class Diagram image
- §7.1 — Activity Diagram (UC11) image
- §8.2 — State Machine Diagram (Driver) image
- §9.1 — Navigation map image

---

## Academic constraints

This is a graded university submission. Requirements compliance takes priority over elegance. Do not remove, rename, or simplify any entity, relation, or class that is part of the 15-class / 12-relation model inventory. Do not deviate from the approved tech stack (Java, JavaFX, Maven, Hibernate, SQLite). The `mp01`/`mp02` packages are independent prior submissions — do not touch them.
