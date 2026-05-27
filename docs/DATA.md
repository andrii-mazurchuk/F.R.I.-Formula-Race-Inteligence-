# FRi — Extended Data Catalogue

Additional numerical data layers that can be added to the system beyond the current 15-class model. Each entry includes the data source, proposed class design, how it plugs into the existing architecture, and what analytics it unlocks.

> This is a design reference for future expansion. None of these are part of the current submission model. Implement only after the base 15-class system is complete.

---

## 1. LapTime — Per-lap timing data

**Source:** FastF1 (Python), OpenF1 REST API (`/laps` endpoint)
**Priority:** High — biggest analytical payoff for lowest complexity cost.

### Class design

```java
@Entity
public class LapTime {
    private int lapNumber;           // 1-based lap number within the race
    private long lapTimeMs;          // total lap time in milliseconds
    private Long sector1Ms;          // S1 time in ms (nullable — may be missing on lap 1)
    private Long sector2Ms;          // S2 time in ms (nullable)
    private Long sector3Ms;          // S3 time in ms (nullable)
    private String compound;         // tyre compound at this lap: Soft/Medium/Hard/Inter/Wet
    private int tyreAge;             // laps completed on this set of tyres at this lap
    private boolean isPitOutLap;     // first lap of a stint — typically an outlier
    private boolean isPitInLap;      // final lap before a pit stop — typically an outlier

    // Owner
    private RaceResult raceResult;   // composition owner
}
```

### Architecture plug-in

- **Relation:** `RaceResult ◆──* LapTime` — Composition 1:N. LapTime cannot exist without its RaceResult.
- **Repository:** No standalone repository. Access always via `raceResult.getLapTimes()`. If a filtered query is needed (e.g. fastest lap per compound per driver), add `LapTimeRepository.findByRaceResultAndCompound(RaceResult, String)`.
- **Seed:** Add after RaceResults in the existing seed order. Each RaceResult gets N LapTime records (one per lap completed — DNF results have fewer).
- **Hibernate:** `@OneToMany(mappedBy = "raceResult", cascade = ALL, orphanRemoval = true)` on RaceResult. `@ManyToOne` back-ref on LapTime.

### Analytics unlocked

| Chart | Description |
|---|---|
| Tire degradation curve | Lap time (ms) vs. tyre age — per compound, per driver, per race |
| Stint comparison | Overlay degradation curves for Driver A vs. Driver B on the same compound |
| Lap time consistency | Variance / standard deviation of lap times per driver per race |
| Sector evolution | S1/S2/S3 improvement or decline over a stint |
| Outlier detection | Flag pit-in and pit-out laps automatically (`isPitInLap` / `isPitOutLap`) |

---

## 2. WeatherSnapshot — Race session weather

**Source:** FastF1 (`session.weather_data`), OpenF1 REST API (`/weather` endpoint)
**Priority:** Medium — low row count, correlates directly with lap time variance.

### Class design

```java
@Entity
public class WeatherSnapshot {
    private int sessionMinute;       // minutes elapsed since session start
    private double airTempC;         // air temperature in °C
    private double trackTempC;       // track surface temperature in °C
    private double humidity;         // relative humidity 0–100 %
    private double windSpeedKph;     // wind speed in km/h
    private int windDirectionDeg;    // wind direction 0–359°
    private boolean rainfall;        // true if rain detected

    // Owner
    private Race race;               // composition owner
}
```

### Architecture plug-in

- **Relation:** `Race ◆──* WeatherSnapshot` — Composition 1:N. Snapshots are taken at regular intervals during the race (typically every 1–5 minutes).
- **Repository:** No standalone repository. Access via `race.getWeatherSnapshots()`. A convenience method `WeatherSnapshotRepository.findByRace(Race)` is acceptable if the collection is large.
- **Seed:** Add after Races in the seed order. Each race gets ~20–60 snapshot records depending on race duration.
- **Hibernate:** Same pattern as LapTime — `@OneToMany` on Race, `@ManyToOne` back-ref on WeatherSnapshot.

### Analytics unlocked

| Chart | Description |
|---|---|
| Track temp over race | Line chart — trackTempC vs. sessionMinute |
| Condition correlation | Scatter plot — average lap time vs. track temp across races in a season |
| Rainfall events | Annotate lap time chart with rainfall periods (vertical bands) |
| Tyre choice context | Overlay compound choices (from LapTime) with track temp to explain strategy |

---

## 3. GapData — Interval and gap-to-leader per lap

**Source:** OpenF1 REST API (`/intervals` endpoint), FastF1 timing data
**Priority:** Medium — enables battle and strategy visualisation.

### Class design

```java
@Entity
public class GapData {
    private int lapNumber;           // lap number this measurement corresponds to
    private Long gapToLeaderMs;      // gap to race leader in ms (null if driver IS the leader)
    private Long intervalMs;         // gap to car directly ahead in ms (null if leading)

    // Owner
    private RaceResult raceResult;   // composition owner
}
```

### Architecture plug-in

- **Relation:** `RaceResult ◆──* GapData` — Composition 1:N. One GapData per lap per driver.
- **Repository:** No standalone repository. Always access via `raceResult.getGapData()`.
- **Seed:** Add after RaceResults. Each RaceResult gets N GapData records matching its lap count (DNF results have fewer).
- **Hibernate:** Same `@OneToMany` / `@ManyToOne` pattern as LapTime.

### Analytics unlocked

| Chart | Description |
|---|---|
| Gap to leader over race | Line chart — gapToLeaderMs vs. lapNumber for selected drivers |
| Battle detection | Interval < 1000ms over multiple laps = on-track battle — highlight zone |
| Undercut/overcut visualisation | Gap before and after pit window — shows whether pit strategy gained or lost time |
| Position change heatmap | Combine with RaceResult.startingGrid to show position flow per lap |

---

## 4. TelemetryPoint — High-frequency car telemetry

**Source:** FastF1 (`lap.get_telemetry()`) — sampled at ~240Hz per lap
**Priority:** Low for base system. High visual impact, high data volume.

### Class design

```java
@Entity
public class TelemetryPoint {
    private int distanceM;           // distance from lap start in metres
    private double speedKph;         // car speed in km/h
    private int throttlePct;         // throttle application 0–100
    private int brakePct;            // brake application 0–100 (0 or 100 in F1 — binary)
    private int gear;                // current gear 1–8
    private int rpm;                 // engine RPM
    private boolean drsOpen;         // DRS activation flag

    // Owner — attached to a specific lap of a specific driver
    private LapTime lapTime;         // composition owner (requires LapTime to be added first)
}
```

### Architecture plug-in

- **Relation:** `LapTime ◆──* TelemetryPoint` — Composition 1:N. Requires LapTime (§1) to be in the model first.
- **Data volume warning:** ~1,000–2,000 TelemetryPoints per lap × 50 laps × 20 drivers × N races = tens of millions of rows at full scale. **Limit seed data to 1–2 selected laps per driver** (e.g. fastest lap only) to keep SQLite manageable.
- **Repository:** No standalone repository. Access via `lapTime.getTelemetryPoints()`.
- **Hibernate:** `@OneToMany` on LapTime, `@ManyToOne` back-ref on TelemetryPoint.

### Analytics unlocked

| Chart | Description |
|---|---|
| Speed trace overlay | Speed (km/h) vs. distance — compare two drivers on the same lap/circuit |
| Throttle/brake map | Throttle % and brake % vs. distance — shows driving style differences |
| Gear map | Gear vs. distance — visualise braking zones and acceleration points |
| DRS activation zones | Annotate speed trace with DRS open/closed periods |

---

## Integration summary

### Updated seed order (additions in bold)

```
Seasons → EngineSuppliers → Circuits → Teams → Cars → Drivers
→ Races → Sectors → RaceResults → PitStops → QualifyingResults
→ Contracts → DriverStandings → ConstructorStandings
→ WeatherSnapshots → LapTimes → GapData → TelemetryPoints
```

### Updated relation inventory additions

| ID | Relation | Type |
|---|---|---|
| R13 | RaceResult `◆──*` LapTime | Composition 1:N |
| R14 | Race `◆──*` WeatherSnapshot | Composition 1:N |
| R15 | RaceResult `◆──*` GapData | Composition 1:N |
| R16 | LapTime `◆──*` TelemetryPoint | Composition 1:N |

### Repository additions

| Repository | Method | Used by |
|---|---|---|
| `LapTimeRepository` | `findByRaceResultAndCompound(RaceResult, String)` | Degradation chart filtered by compound |
| `LapTimeRepository` | `findFastestByRaceResult(RaceResult)` | Fastest lap highlight |
| `WeatherSnapshotRepository` | `findByRace(Race)` | Weather overlay on lap time chart |
| `GapDataRepository` | `findByRaceResultOrderedByLap(RaceResult)` | Gap chart per driver |

All new repositories extend the existing `BaseRepository<T>` — no changes to the base layer required.

---

## Data acquisition

| Source | Access method | Coverage |
|---|---|---|
| **FastF1** | Python library — `pip install fastf1` | 2018–present; telemetry, lap times, weather, sector times |
| **OpenF1 API** | REST API — `openf1.org` | 2023–present; laps, intervals, car data, weather, pit data |
| **Ergast API** | REST API — `ergast.com/mrd` | 1950–2024; results, qualifying, standings, pit stops (basic) |

For the FRi seed data, the recommended approach is to write a one-off Python script using FastF1 to export the data to JSON, then load it in `SeedData.java`. FastF1 caches session data locally after the first fetch — subsequent runs are instant.
