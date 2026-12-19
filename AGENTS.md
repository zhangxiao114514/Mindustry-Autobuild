# AGENTS.md

AutoBuild: client-side Java mod for Mindustry v8 (build 160.7+, Serpulo only). Entrypoint is
`autobuild.AutoBuildMod` (`main` in `mod.hjson`). License CC BY-NC-SA 4.0; no Mindustry code.
Docs: `README.md` / `README.zh-CN.md` (keep both in sync), `CHANGELOG.md` (Keep a Changelog,
current version in `mod.hjson` and the CHANGELOG heading), `DEVLOG.md` (design history, Chinese).

## Build and tests

- JDK 17 required. Gradle 9.8.0 via wrapper (Kotlin DSL). On Windows use `gradlew.bat`; the
  `*.sh` scripts are POSIX/WSL and hardcode `~/jdk17` and `~/mindustry-test`.
- `./gradlew jar` -> `build/libs/mindustry-autobuildDesktop.jar` (bundles `mod.hjson`, `assets/`).
- Mindustry classes are `compileOnly`, fetched from the GitHub release for `v160.7` via ivy.
  Offline: `./gradlew jar -PmindustryJar=/abs/path/dependencies.jar` (in PowerShell quote the whole
  `'-PmindustryJar=...'` argument). Normal Gradle builds/tests still need the Mindustry jar on
  the compile classpath; `test.sh` does not.
- No JUnit: `tasks.test { enabled = false }`. Suites are `main()` classes with manual assertions;
  Gradle registers one `JavaExec` per suite. `./gradlew check` runs all of them; single suite via
  `./gradlew plannerTest`, `defenseTest`, `gridRouterTest`, `latticeSearchTest`,
  `remotePortsTest`, `planningLifecycleTest`. `./gradlew regressionTest` runs the four fast suites
  (`remotePortsTest`, `planningLifecycleTest`, `gridRouterTest`, `latticeSearchTest`);
  `PlannerTest` (400 random seeds) and `DefenseTest` (120 maps) are slow.
- `./test.sh`: pure offline path, no Gradle, network, or Mindustry jar. It compiles only
  `src/autobuild/plan/*.java`, `test/autobuild/*.java`, `test/autobuild/plan/*.java`, then runs
  GridRouterTest, LatticeSearchTest, DefenseTest, PlannerTest. Keep `src/autobuild/plan/` free of
  `arc.*` / `mindustry.*` imports (currently only `java.util`) so this stays true.
- `test/runtime/autobuild/*.java` (`RemotePortsTest`, `PlanningLifecycleTest`,
  `RemotePortsBenchmark`) declare `package autobuild;` but sit under `test/runtime/` because
  Gradle's test source dir is `test/` (it compiles them; `test.sh` excludes them). They need the
  Mindustry jar and run only through Gradle. Do not move them into `test/autobuild/`, which would
  break `test.sh`.
- Benchmarks (`test/autobuild/RouterBenchmark`, `test/autobuild/plan/LatticeBenchmark`,
  `test/runtime/autobuild/RemotePortsBenchmark`) are standalone `main()`s, not wired into Gradle.
- `./gradlew deploy` additionally builds an Android jar via `jarAndroid`, requiring
  `ANDROID_HOME`/`ANDROID_SDK_ROOT` and `d8` on `PATH`. Normal `jar`/`check` (and CI) do not need it.

## In-game checks (manual; need local Mindustry install under `~/mindustry-test`)

- `./run.sh`: build, copy jar to `~/mindustry-test/data/mods/autobuild.jar`, launch client with
  `-gl 3.3` (required under WSLg; default GL 4.6 crashes).
- `./selftest.sh [map[:water][:auto]]`: UI self-test via `-Dautobuild.selftest=<spec>`, needs a
  display; writes screenshots under `~/mindustry-test/data`. `-Dautobuild.record=<dir>` records
  frames.
- `./servertest.sh <map> <item> <drill> <outputs> <mode> [options]` and
  `./servertest-def.sh <map> <turrets> <ammo|-> [options]`: headless `server.jar` runs that pipe
  commands (`abtest`, `abcount`, `abroute`, `abdef`, `abdefcheck`, `abwave`, `abwavecount`; see
  `ServerTest.java` / `ServerDefenseTest.java`) and grep logs. Env overrides: `MEASURE`, `WAVES`,
  `FIGHT`.
- `./deploy.sh`: copies built jar to WSL test profile and Windows mods folder (override with
  `MINDUSTRY_WIN_MODS`).

## Architecture and invariants

- `src/autobuild/plan/`: dependency-free planners and shared helpers: `DrillLayoutPlanner`,
  `DefensePlanner`, `EnemyRoutes`, `GridRouter`, `PowerNetwork`, `StateHeap`.
- `src/autobuild/`: game side. `BuildJob` is the job contract: `settings()`, `portKinds()`,
  `prepare()` (main thread, snapshots the region), `search()` (background thread, reports gray
  replay frames through `Progress`), `copyForSearch()`; implementations are `DrillFieldJob` and
  `DefenseJob`. `AutoBuildMod` is UI + state machine and owns the single daemon planner executor.
  Also `RemotePorts` (ports outside the region), `Port`/`PortKind`/`PlanResult`, `Tr`,
  `ServerTest`/`ServerDefenseTest`, `ClientSelfTest`.
- Do not touch live world or mutable job settings from the planner thread; snapshot on main
  thread, keep cancellation checks (`DrillLayoutPlanner.CancelledException`) in search loops, and
  respect replay/preview bounds (max 120 frames, 50,000 recorded plans, 12 kept alternatives).
  `docs/STABILITY.md` records the reasoning and constraints; it is a historical patch report based
  on 1.3.6 (its "1.3.6-local.1" version is stale — use `mod.hjson`).
- Localization: all user-visible text goes through `Tr` with keys prefixed `autobuild.` in
  `assets/bundles/bundle.properties` (English) and `bundle_zh_CN.properties` (Chinese); add keys to
  both. Planner failures are returned as key + args and rendered as `autobuild.fail.<key>`.
