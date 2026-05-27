# FRi — Relation Implementation Reference

All 9 AIMS relations mapped to the FRi domain. For each: what the relation represents, where it appears
in the model, and how it will be implemented. No code — implementation detail is in words only.

---

## R1 — Simple Bidirectional Association

**What it represents:** Two classes that need to navigate to each other. No data on the link itself,
no ownership — neither class creates or destroys the other. Pure mutual reference.

**Status: IMPLEMENTED (2 instances)**

- **Race ↔ Circuit (R7 in domain model):** Many races are held at the same circuit across seasons.
  Race holds a reference to its Circuit. Circuit holds a list of all Races ever held there. No
  attributes on the link. Neither owns the other — a Circuit exists independently of whether any
  Race references it.

- **Team ↔ EngineSupplier (R11 in domain model):** Many teams can share one engine supplier.
  Team holds a reference to its EngineSupplier. EngineSupplier holds a list of all Teams it
  powers. Again, no data on the link, no ownership.

Both follow the standard pattern: one side is the owner that drives link creation and dissolution.
Both sides are always kept consistent — setting one side immediately sets the other.

---

## R2 — Association Class (Attribute Relation)

**What it represents:** A many-to-many connection between two classes where the connection itself
carries data attributes. The link is not a simple reference — it is a full object with its own
fields that describe how or under what conditions the two ends are related.

**Status: IMPLEMENTED (5 instances)**

- **RaceResult (Driver × Race):** Carries starting grid position, finishing position or DNF reason
  (mutually exclusive — XOR invariant), points scored, and fastest lap flag. One RaceResult per
  driver per race. At most one fastest lap per race.

- **QualifyingResult (Driver × Race):** Carries Q1, Q2, Q3 lap times (each optional, each
  requiring the previous) and the final grid position. One QualifyingResult per driver per race.

- **Contract (Driver × Team):** Carries start season, end season (optional), and annual salary.
  This is a bag — the same driver-team pair may appear multiple times across different eras. Stored
  as a List on both sides rather than a Set, intentionally allowing duplicates.

- **DriverStanding (Driver × Season):** Carries total points (add-only, no direct setter),
  final championship position, and wins. One DriverStanding per driver per season.

- **ConstructorStanding (Team × Season):** Same structure as DriverStanding but for teams.
  One ConstructorStanding per team per season.

All five follow the same creation flow: the association class constructor validates all fields,
then registers itself on both ends. Destruction calls both ends to remove the reference.

---

## R3 — Composition

**What it represents:** A Part that is owned entirely by a Whole. The Part cannot exist without
its Whole, was created for the Whole, and must be destroyed when the Whole is destroyed. External
code cannot create a Part independently — only the Whole's factory method creates Parts.

**Status: IMPLEMENTED (5 instances)**

- **Team ◆── Car (R8):** A Car has no identity outside its Team. Created via Team's factory.
  Cascade-deleted when the Team is deleted.

- **Circuit ◆── Sector (R9):** A Sector is a physical segment of a Circuit. No standalone
  existence. Minimum three sectors per circuit (F1 domain rule). Created via Circuit's factory.

- **RaceResult ◆── PitStop (R10):** A PitStop belongs to exactly one race result. No meaning
  without the result it is part of. Lap number is unique within the result. Created via
  RaceResult's factory.

- **Driver ◆── FullName (R12):** FullName is a complex attribute (value object) embedded within
  Driver. Constructed by the Driver constructor, never reassigned. In Hibernate this is @Embedded
  — always loaded with the Driver, no separate query.

- **Season ◆── Race (R6):** A Race belongs to exactly one Season and its round number is only
  meaningful within that Season. Treated as composition: Race is created as part of a Season,
  cascade-deleted with it.

Part constructors are package-private. The only public creation path goes through the Whole's
factory method. Destruction cascades from Whole to all Parts.

---

## R4 — Qualified Association

**What it represents:** Composition (or ownership) where a specific Part needs to be retrieved
directly by a key without iterating the whole collection. The key is a stable, unique identifier
within the scope of the Whole. Backing store changes from a Set to a Map, and a qualified getter
is exposed that returns Optional.

**Status: DEFINED BUT NOT YET IMPLEMENTED — will be added before repository/controller work**

Three natural candidates already exist in the model because the domain model specifies uniqueness
constraints on Part identifiers within their Whole:

- **Season → Race by round number:** Round is unique within a Season. The backing store on Season
  becomes a TreeMap keyed by round number. A getRace(int round) method returns Optional<Race>,
  allowing direct lookup without iterating the full race calendar.

- **Circuit → Sector by sector number:** Sector number is unique within a Circuit. Same pattern —
  TreeMap keyed by sectorNumber, getSector(int number) returns Optional<Sector>.

- **RaceResult → PitStop by lap number:** Lap is unique within a RaceResult. TreeMap keyed by lap,
  getPitStop(int lap) returns Optional<PitStop>. This is particularly useful when displaying pit
  stop details for a specific lap in the race results view.

No new classes or data. The uniqueness was already documented — this is just the correct Java
implementation of that constraint. TreeMap is used (not HashMap) because ordering by key is
meaningful in all three cases: rounds in order, sectors in order, laps in order.

---

## R5 — Overlapping Classification

**What it represents:** A single object simultaneously holds multiple roles, where each role has
its own distinct set of attributes and its own computations. The set of active roles varies per
instance. Roles are independent of each other. Implemented via an EnumSet of active roles plus
one nullable role-data object per possible role. A two-phase construction pattern is required:
declare roles, populate all role data objects, then call finalizeProfiles() which validates
completeness.

**Status: DESIGN APPROVED — not yet implemented**

**Host class: Driver (abstract base)**

A Driver simultaneously holds one or more analytical performance profiles depending on what data
exists about them. The set of active profiles varies per driver instance — a rookie with few races
may only have CONSISTENCY_PROFILE; a multi-year veteran has all three. Each profile is an
independent analytical lens over a different dimension of performance.

**Role enum: DriverProfileType**

Three values: PACE_PROFILE, RACECRAFT_PROFILE, CONSISTENCY_PROFILE.

**Three profile data classes:**

PACE_PROFILE → PaceProfileData — answers "how fast is this driver over a single lap?" Populated
from QualifyingResult aggregations.
Fields: polePositionCount, frontRowCount, totalQualifyingSessions, averageQualifyingPosition,
bestQualifyingLapMs, teammateQualiBattleWins, teammateQualiBattleTotal.
Computed methods:
- getPoleStrikeRate() — polePositionCount / totalQualifyingSessions; percentage of race weekends
  where this driver took pole.
- getFrontRowRate() — frontRowCount / totalQualifyingSessions; broader than pole rate, includes P2.
- getTeammateQualiBattleWinRate() — teammateQualiBattleWins / teammateQualiBattleTotal; the
  classic F1 benchmark — how often does this driver out-qualify their teammate? Hamilton beat
  Rosberg 71% over shared seasons; this surfaces that number directly.
- getQualifyingPositionVsFieldAverage() — averageQualifyingPosition vs (gridSize / 2); positive
  means above average, normalises for grid size differences across seasons.

RACECRAFT_PROFILE → RacecraftProfileData — answers "what does this driver do once the lights go
out?" Populated from RaceResult aggregations.
Fields: totalPositionsGained (sum of startGrid minus finishPosition across all races; negative
total means net positions lost), totalRaces, overtakesCompleted, overtakesAttempted,
racePaceDeltaVsTeammatePct (positive = faster than teammate in race trim; negative = slower),
teammateRaceBattleWins, teammateRaceBattleTotal.
Computed methods:
- getAveragePositionsGainedPerRace() — totalPositionsGained / totalRaces; distinguishes chargers
  from front-runners.
- getOvertakeSuccessRate() — overtakesCompleted / overtakesAttempted; filters divebombs that do
  not stick, rewards clean moves.
- getTeammateRaceBattleWinRate() — teammateRaceBattleWins / teammateRaceBattleTotal; race-trim
  equivalent of the quali battle.
- getRacePaceAdvantageLabel() — formats racePaceDeltaVsTeammatePct as a human-readable string
  with sign and context, e.g. "+0.31% faster than teammate in race pace".

CONSISTENCY_PROFILE → ConsistencyProfileData — answers "can this driver be relied on to score
points every weekend?" Populated from RaceResult aggregations.
Fields: pointsFinishes (races finishing P1–P10), totalRaces, longestPointsStreak (max consecutive
races with at least one point), driverFaultDNFs (crashes and spins — driver responsible),
mechanicalDNFs (engine and hydraulics — not driver's fault), classifiedFinishes.
Computed methods:
- getPointsFinishRate() — pointsFinishes / totalRaces; Hamilton career ~80%, most midfield
  drivers ~40–55%.
- getDNFRate() — (driverFaultDNFs + mechanicalDNFs) / totalRaces.
- getReliabilityScore() — score 0–100; driverFaultDNFs weighted 2× heavier than mechanicalDNFs
  (formula: 100 minus (driverFaultDNFs × 10 plus mechanicalDNFs × 5), floor at 0). Self-inflicted
  retirements penalised more because they are avoidable.
- getConsistencyRating() — composite 0–100 combining: pointsFinishRate × 50 (points scoring is
  most important), plus reliabilityScore × 0.3, plus a streak bonus capped at 20 races. Produces
  a single number suitable for a radar chart comparison in the Analytics tab.

**How Driver holds the profiles:**

Driver abstract base declares: EnumSet<DriverProfileType> activeProfiles (set at construction),
one nullable field per profile data class (null if profile not active), and a boolean
profilesFinalized (false until finalizeProfiles() is called).

Phase 1 — populate: setPaceProfileData(...), setRacecraftProfileData(...),
setConsistencyProfileData(...) each guard against being called after finalization and against
being called for a profile not declared in activeProfiles.

Phase 2 — finalize: finalizeProfiles() validates that every profile in activeProfiles has a
non-null data object, then sets profilesFinalized = true. Throws if any declared profile is
missing its data.

Read API: hasProfile(DriverProfileType) for cheap pre-checks; getPaceProfile(),
getRacecraftProfile(), getConsistencyProfile() each return Optional of the data class.

**Analytics tab payoff:**

When UC11 compares two drivers, the controller calls each Optional getter. Panels only render if
at least one driver has that profile. A driver with two races only unlocks CONSISTENCY_PROFILE.
A multi-year veteran has all three. The comparison code accepts the profile data objects directly
and renders side-by-side without needing to know which specific driver is on each side.

---

## R6 — Dynamic Classification

**What it represents:** An object whose type changes over time. It starts as one classification,
transitions to another, carries its core identity with it, and can only be one classification at
a time. Each state has its own distinct set of state-specific attributes. Implemented via an
abstract base class holding identity data plus concrete subclasses for each state. Transition
methods on the concrete subclasses create the next state object, transfer associations, and mark
the old object as dead.

**Status: CONCEPTUALLY PRESENT AS ENUM — needs restructuring to proper pattern**

**Host class: Driver career status**

The careerStatus enum (ACTIVE, RESERVE, RETIRED) plus statusChangedDate already exist in the
model and the state diagram is fully documented. The restructuring converts this to:

Abstract Driver base class — holds all identity fields that survive transitions: race number,
nationality, debut year, FullName (embedded), championship years, first podium, max race number
class attribute. Also holds all associations that persist across states: RaceResults,
QualifyingResults, Contracts, DriverStandings. The base constructor is protected.

ActiveDriver concrete subclass — state-specific data: current team seat, whether the driver is
leading the championship. Can transition to ReserveDriver (loses race seat, contract continues)
or RetiredDriver (announces retirement). statusChangedDate is set to today at transition.

ReserveDriver concrete subclass — state-specific data: reference to the primary driver being
backed up, number of practice sessions permitted per season. Can transition to ActiveDriver
(promoted or replacement) or RetiredDriver (contract expires without return).

RetiredDriver concrete subclass — state-specific data: retirement date, retirement reason. Can
transition to ActiveDriver only (rare comeback path — e.g. drivers returning mid-season).

Each transition method follows the exact AIMS protocol: check alive, prepare transition (mark
dead, remove from extent), create new state object, transfer associations, finalize (clear old
collections), return new object. The caller replaces their reference.

---

## R7 — Multiple Classification via Interface

**What it represents:** A class has primary type identity from an inheritance chain (extends) and
additionally satisfies one or more capability contracts from a completely different hierarchy
(implements). Code that depends only on the interface works with all implementing classes without
knowing which concrete type it holds.

**Status: NOT YET IMPLEMENTED — design agreed**

**Interface: ChampionshipContestant**
**Implementing classes: Driver (abstract base) and Team**

Driver and Team are in completely separate class hierarchies with no shared superclass. Both
participate in the F1 championship in different capacities. The interface defines four methods:

getContestantName() — returns a display-ready name string. On Driver this combines first initial
and last name with a nationality code. On Team this returns team name plus engine supplier name.

getTotalChampionshipTitles() — career-level metric. On Driver this is computed from the size of
the existing championshipYears TreeSet (already stored on Driver — no new data). On Team this is
computed by counting all ConstructorStanding records where final position equals one (navigates
the existing association — no new data stored).

getPointsInSeason(Season) — season-level metric. On Driver this navigates the existing
DriverStanding collection to find the record matching the given season and returns its total
points. On Team this navigates ConstructorStanding the same way. No new data in either case.

getFinalPositionInSeason(Season) — same navigation pattern, returns the final championship
position for the given season. Returns -1 if no standing exists for that season (driver or team
did not participate).

All four interface methods are pure computations over data that already exists in the model
through existing associations. Nothing new is stored. The payoff is in the Analytics controller:
championship comparison code accepts List<ChampionshipContestant> and works identically whether
it receives a list of drivers, a list of teams, or a mixed list.

---

## R8 — Multi-Aspect Inheritance

**What it represents:** An object classified along two completely independent axes simultaneously,
where any combination of variants across the axes is valid. Implemented with generics: the base
class is generic over one axis, concrete subclasses cover the other axis while remaining generic
over the first. N variants on Axis 1 plus M variants on Axis 2 produces N plus M classes rather
than N times M.

**Status: NOT YET IMPLEMENTED — design agreed**

**Host: Race**
**Axis 1 (Weekend Format): StandardWeekend, SprintWeekend**
**Axis 2 (Completion Status): CompletedStatus, CancelledStatus, PostponedStatus**

The two axes are completely independent. Any race can be any format and end in any status.
The 2021 Belgian GP was a standard weekend that was effectively cancelled after two laps behind
the safety car. The 2023 Azerbaijan GP was a sprint weekend that completed normally.

Abstract Race base (generic over CompletionStatus) — holds all shared fields: name, date, round,
total laps, circuit, season, all race results. Declares three abstract methods that each format
subclass must implement: getWeekendSchedule (returns the ordered list of sessions for the
weekend), getPracticeSessionCount (how many free practice sessions the format includes), and
getTotalWeekendChampionshipPoints (maximum points available across the entire weekend). The base
also provides two non-abstract methods that call these abstract ones: getWeekendSummary (builds a
formatted description string using all three abstract methods — this is the key polymorphic
dispatch point) and isAnalyticsReady (delegates to the completion status object to determine
whether result data exists and charts can be rendered).

StandardWeekend subclass — fp3Included boolean tracks whether the weekend has three practice
sessions (some 2022+ weekends dropped FP3). getWeekendSchedule returns FP1, FP2, optionally FP3,
Qualifying, Race in that order. getPracticeSessionCount returns 2 or 3 based on fp3Included.
getTotalWeekendChampionshipPoints returns 26 (25 race + 1 fastest lap bonus). Also computes
practice session ratio — what fraction of total weekend sessions are practice — used to annotate
the driver preparation context in the race detail panel.

SprintWeekend subclass — holds sprint race lap count (typically 17-19 laps, roughly 100km) and
sprint winner points (currently 8 in FIA regulations). getWeekendSchedule returns FP1, Sprint
Qualifying, Sprint Race, Qualifying, Race. getPracticeSessionCount returns 1 (only FP1 exists).
getTotalWeekendChampionshipPoints returns sprint winner points plus 26. Also computes sprint
points weight (sprint points as a percentage of total weekend points) and total competitive laps
(sprint laps plus race laps combined) — both shown in the race weekend summary panel.

CompletedStatus — holds total classified finishers and safety car and red flag deployment counts.
Computes: chaos rating (a categorical label — Clean, Moderate, Chaotic, Extreme — based on
safety car and red flag counts weighted differently), classification rate (percentage of starters
who were classified as finishers), and whether the race was a high-incident race (threshold:
two or more safety cars or any red flag). All three shown in the Races tab detail panel.

CancelledStatus — holds cancellation reason, the date cancellation was announced, and the
original planned race date. Computes: days notice given before cancellation, whether it was a
last-minute cancellation (less than 14 days notice), and an impact category (Low / Medium / High)
based on notice period. Shown in the season calendar with appropriate warning flags.

PostponedStatus — holds original date, rescheduled date (nullable if not yet confirmed), and
postponement reason. Computes: whether a new date has been confirmed, days postponed (difference
between original and rescheduled dates), and delay category (Minor / Significant / Major) based
on day count. Shown in the season calendar with rescheduling status badge.

---

## R9 — Polymorphism via Abstract Base Class

**What it represents:** Multiple concrete classes share common fields and behavior in one abstract
base, but differ in how they compute or produce certain values. The varying behavior is declared
as abstract methods. Code depending on the base type works with any concrete subclass
polymorphically. The base may itself call its own abstract methods — this is the key demonstration
of the pattern.

**Status: NOT YET IMPLEMENTED — design agreed**

**Abstract base: Standing**
**Concrete subclasses: DriverStanding, ConstructorStanding**

Both standing classes share identical data: total points (add-only, no direct setter), final
championship position, wins count, and owning season. They share identical validation rules for
all three fields. The difference lies in who the participant is and what the scoring ceiling is.

Abstract Standing base — holds all shared fields with their validated setters. The addPoints
method lives here once: it rejects negative deltas with a red error and increments total points.
Declares three abstract methods: getParticipantName (the display name for the standings table),
getMaxPossiblePointsInSeason (the theoretical maximum points the participant could have scored —
this is where the subclasses genuinely differ), and getChampionshipType (the label for the
standings section header). Provides three non-abstract methods that use the abstract ones:
getEfficiencyRating calls getMaxPossiblePointsInSeason to compute what percentage of the maximum
the contestant actually scored — same formula, different denominator per subclass — this is the
core polymorphic computation. getStandingsSummary calls getParticipantName and getChampionshipType
to build a formatted display line. getWinRate and getPointsPerRound are pure shared computations
that need no overriding.

DriverStanding concrete subclass — holds a reference to the Driver. getParticipantName returns
last name plus first initial. getMaxPossiblePointsInSeason returns total races multiplied by 26
(25 points for a race win plus the one-point fastest lap bonus — this is the driver championship
ceiling). getChampionshipType returns the Drivers Championship label. Also registers itself with
both the Driver and the Season on construction.

ConstructorStanding concrete subclass — holds a reference to the Team. getParticipantName returns
team name plus engine supplier name in parentheses. getMaxPossiblePointsInSeason returns total
races multiplied by 44 — this is because a constructor can score through both their drivers
simultaneously, so the ceiling is first place (25) plus second place (18) plus one fastest lap
bonus per race, totaling 44. getChampionshipType returns the Constructors Championship label.

The critical demonstration of R9: getEfficiencyRating in the abstract base calls
getMaxPossiblePointsInSeason which returns 26 per race for a driver and 44 per race for a
constructor. The same formula in the base produces genuinely different results because the
ceiling differs. The Seasons tab controller calls renderStandings once with a list of
DriverStandings and once with a list of ConstructorStandings — the same rendering code handles
both because it depends only on the abstract Standing type.

Standing also connects to R7: the getParticipant method (abstract, returns ChampionshipContestant)
links the two patterns. DriverStanding returns the Driver, ConstructorStanding returns the Team —
both are ChampionshipContestant implementors.

---

## Summary Table

| Relation | Name | Status | Where |
|---|---|---|---|
| R1 | Simple Bidirectional Association | Implemented | Race↔Circuit, Team↔EngineSupplier |
| R2 | Association Class | Implemented (5×) | RaceResult, QualifyingResult, Contract, DriverStanding, ConstructorStanding |
| R3 | Composition | Implemented (5×) | Car, Sector, PitStop, FullName, Race-in-Season |
| R4 | Qualified Association | Defined — not yet coded | Season→Race by round, Circuit→Sector by number, RaceResult→PitStop by lap |
| R5 | Overlapping Classification | Design approved — not yet coded | Driver with PaceProfileData, RacecraftProfileData, ConsistencyProfileData |
| R6 | Dynamic Classification | Restructuring needed | Driver → ActiveDriver, ReserveDriver, RetiredDriver |
| R7 | Interface / Multiple Classification | Not yet coded | ChampionshipContestant on Driver + Team |
| R8 | Multi-Aspect Inheritance | Not yet coded | Race<T>: StandardWeekend/SprintWeekend × CompletedStatus/CancelledStatus/PostponedStatus |
| R9 | Polymorphism via Abstract Base | Not yet coded | Standing → DriverStanding, ConstructorStanding |
