# FRi — Formula Race Intelligence: Architecture Reference

Codename: **FRi**. Full-scale MAS course project. Domain: Formula 1.
MP01 and MP02 remain as independent submissions in `mp01`/`mp02` packages.

---

## 1. Tech Stack

| Concern | Decision | Finality |
|---|---|---|
| Language | Java (monolith) | Final |
| Root package | `src/fri/` | Final |
| UI framework | JavaFX | Final |
| Build tool | Maven | Final |
| ORM | Hibernate 6 + `hibernate-community-dialects` | Final |
| Database | SQLite (embedded, single file) | Final |
| Persistence strategy | Hibernate manages all CRUD — no ObjectPlus | Final |
| Seed data | Programmatic seed via `SeedData.java` on first run | Final |

---

## 2. Package Structure

```
src/
  fri/
    model/
      FullName.java
      Driver.java
      Team.java
      Car.java
      EngineSupplier.java
      Season.java
      Race.java
      Circuit.java
      Sector.java
      RaceResult.java
      QualifyingResult.java
      Contract.java
      DriverStanding.java
      ConstructorStanding.java
      PitStop.java
    repository/
      BaseRepository.java         generic CRUD (save, findById, findAll, delete)
      DriverRepository.java
      TeamRepository.java
      SeasonRepository.java
      RaceRepository.java
      CircuitRepository.java
      RaceResultRepository.java
      QualifyingResultRepository.java
      ContractRepository.java
      DriverStandingRepository.java
      ConstructorStandingRepository.java
    ui/
      MainApp.java                JavaFX Application subclass — primary stage setup
      DriversController.java
      RacesController.java
      SeasonsController.java
      TeamsController.java
      AnalyticsController.java
    util/
      HibernateUtil.java          SessionFactory singleton — init and teardown
      SeedData.java               populates DB on first run
      ConsoleColorBuilder.java
    Main.java                     entry point — init Hibernate, launch JavaFX
```

Entities that are pure composition parts (Car, Sector, PitStop) and value objects (FullName)
do not need dedicated repositories — they are always accessed through their owner.

---

## 3. Entities (15)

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

---

## 4. Business Relations (12)

| # | Relation | Type |
|---|---|---|
| R1 | Driver ↔ Race via `RaceResult` | M:N association class |
| R2 | Driver ↔ Race via `QualifyingResult` | M:N association class |
| R3 | Driver ↔ Team via `Contract` | M:N association class (bag) |
| R4 | Driver ↔ Season via `DriverStanding` | M:N association class |
| R5 | Team ↔ Season via `ConstructorStanding` | M:N association class |
| R6 | Season `1──*` Race | 1:N |
| R7 | Race `*──1` Circuit | N:1 |
| R8 | Team `◆──*` Car | Composition 1:N |
| R9 | Circuit `◆──*` Sector | Composition 1:N |
| R10 | RaceResult `◆──*` PitStop | Composition 1:N |
| R11 | Team `*──1` EngineSupplier | N:1 |
| R12 | Driver `◆──1` FullName | Complex attribute (composition) |

---

## 5. UI Structure

Five tabs — all data fetched from SQLite via Hibernate:

| Tab | Left panel | Right panel |
|---|---|---|
| Drivers | Searchable driver list | Stats card + inner tabs: Race History, Qualifying, Contracts |
| Races | Race list filtered by season | Results grid + Qualifying grid |
| Seasons | Season picker | Driver standings + Constructor standings + race calendar |
| Teams | Team list | Active drivers, car list, contract history |
| Analytics | Controls (season, driver compare selectors) | Points progression chart, grid→finish delta, constructor standings bar |

**M:N showcase:** Drivers tab → Race History (one driver → all races via RaceResult association). Races tab → Results (one race → all drivers via RaceResult association). Navigation uses the defined Hibernate association, not raw queries.

UI mockup (fully interactive HTML): `docs/FRI/ui_mockup.html`.

---

## 6. Database & Persistence

### Technology

| Component | Choice |
|---|---|
| ORM | Hibernate 6 |
| Dialect | `org.hibernate.community.dialect.SQLiteDialect` (from `hibernate-community-dialects`) |
| JDBC driver | `sqlite-jdbc` (org.xerial) |
| Database file | `fri.db` in project root |
| Schema management | `hibernate.hbm2ddl.auto=update` — Hibernate generates and maintains DDL |

### Key Maven dependencies

```xml
<dependency>
    <groupId>org.hibernate.orm</groupId>
    <artifactId>hibernate-core</artifactId>
    <version>6.4.4.Final</version>
</dependency>
<dependency>
    <groupId>org.hibernate.orm</groupId>
    <artifactId>hibernate-community-dialects</artifactId>
    <version>6.4.4.Final</version>
</dependency>
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.45.1.0</version>
</dependency>
```

### hibernate.cfg.xml (key properties)

```xml
<property name="hibernate.dialect">
    org.hibernate.community.dialect.SQLiteDialect
</property>
<property name="hibernate.connection.driver_class">org.sqlite.JDBC</property>
<property name="hibernate.connection.url">jdbc:sqlite:fri.db</property>
<property name="hibernate.hbm2ddl.auto">update</property>
<property name="hibernate.show_sql">false</property>
```

### Repository pattern

`BaseRepository<T>` provides `save`, `findById`, `findAll`, `delete` via Hibernate Session.
Each entity-specific repository extends it and adds domain queries (e.g. `DriverRepository.findByRaceNumber`, `RaceRepository.findBySeason`).
Composition parts (Car, Sector, PitStop) and FullName are always accessed through their owner — no standalone repository.

### Seed data

`SeedData.java` runs once on application startup if the database is empty. It creates sample
entities in dependency order and persists them via the repository layer:

```
Seasons → EngineSuppliers → Circuits → Teams → Cars → Drivers
→ Races → Sectors → RaceResults → PitStops → QualifyingResults
→ Contracts → DriverStandings → ConstructorStandings
```

---

## 7. Open Approvals Before Implementation

1. ✅ Entity list (15 classes) — approved
2. ✅ UI mockup structure — approved
3. ✅ Database — SQLite + Hibernate 6, approved
4. ✅ Repository pattern — generic `BaseRepository<T>`, approved
5. ✅ UI framework — JavaFX, approved
6. ✅ Build tool — Maven, approved
7. ✅ Non-trivial UC — UC11 (Compare Driver Performance), approved
8. ✅ State diagram class — Driver (`careerStatus` lifecycle), approved
9. ❌ Documentation template fully filled — pending
