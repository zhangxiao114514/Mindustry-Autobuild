# AGENTS.md

AutoBuild: client-side **Java/JVM mod** for Mindustry v8 (build 160.7+, Serpulo only; no Erekir),
not a JSON content mod. `mod.hjson` at the repo root sets `main: "autobuild.AutoBuildMod"`
(`AutoBuildMod extends Mod`), `java: true`, and `minGameVersion: 160`; gameplay is Java code against
Mindustry APIs, and localization is merged from `assets/bundles/bundle*.properties`. License
CC BY-NC-SA 4.0: do not copy Mindustry source or bundle game classes (Mindustry is `compileOnly`).
Docs: `README.md` / `README.zh-CN.md` (keep both in sync), `CHANGELOG.md` (Keep a Changelog;
released version matches `mod.hjson`; record pending changes under `[Unreleased]`), `DEVLOG.md`
(design history, Chinese).

## Build and tests

- JDK 17 required (`options.release = 17`, UTF-8). Gradle 9.8.0 via wrapper (Kotlin DSL,
  `build.gradle.kts`). On Windows use `gradlew.bat`; `*.sh` scripts are POSIX/WSL.
- `./gradlew jar` -> `build/libs/mindustry-autobuildDesktop.jar`, bundling compiled classes,
  `mod.hjson`, `icon.png`, and `assets/` (no Mindustry/game dependencies).
- Mindustry classes are `compileOnly`, fetched from the `v160.7` GitHub release via ivy. Offline:
  `./gradlew jar -PmindustryJar=/abs/path/dependencies.jar` (in PowerShell quote the whole
  `'-PmindustryJar=...'` argument). `testImplementation` reuses `configurations.compileClasspath`;
  normal Gradle builds/tests need a game jar, `test.sh` does not.
- No JUnit: `tasks.test { enabled = false }`. Suites are `main()` classes with manual assertions;
  Gradle registers one `JavaExec` per suite. `./gradlew check` runs all six: `plannerTest`,
  `defenseTest`, `gridRouterTest`, `latticeSearchTest`, `remotePortsTest`,
  `planningLifecycleTest` (single suite: `./gradlew gridRouterTest`). `./gradlew regressionTest` runs
  the four fast suites (`remotePortsTest`, `planningLifecycleTest`, `gridRouterTest`,
  `latticeSearchTest`); `PlannerTest` (400 random seeds) and `DefenseTest` (120 maps) are slow.
- `./test.sh`: pure offline path—no Gradle, network, or Mindustry jar. Compiles only
  `src/autobuild/plan/*.java`, `test/autobuild/*.java`, `test/autobuild/plan/*.java`, then runs
  GridRouterTest, LatticeSearchTest, DefenseTest, PlannerTest. Keep `src/autobuild/plan/` free of
  `arc.*` / `mindustry.*` imports (currently only `java.util`) so this stays true.
- `test/runtime/autobuild/*.java` (`RemotePortsTest`, `PlanningLifecycleTest`,
  `RemotePortsBenchmark`) declare `package autobuild;` but sit under `test/runtime/` because
  Gradle's test srcDir is `test/` (recursive) while `test.sh` excludes them. They need the Mindustry
  jar and run only through Gradle. Do not move them into `test/autobuild/`, which would break
  `test.sh`.
- Benchmarks (`test/autobuild/RouterBenchmark`, `test/autobuild/plan/LatticeBenchmark`,
  `test/runtime/autobuild/RemotePortsBenchmark`) are standalone `main()`s, not wired into Gradle.
- CI: `.github/workflows/commitTest.yml` runs `./gradlew check jar` and uploads the desktop jar;
  `release.yml` attaches it to releases; `main.yml` is a scheduled OpenCode API check, not a
  build/test job. `./gradlew deploy` also builds an Android jar via `jarAndroid`, requiring
  `ANDROID_HOME`/`ANDROID_SDK_ROOT` and `d8` on `PATH`; normal `jar`/`check` do not need it.

## In-game checks (manual; need local Mindustry install under `~/mindustry-test`)

- The in-game scripts target WSL/Git Bash and hardcode `~/jdk17` and `~/mindustry-test` (unlike
  `test.sh`, which uses `JAVA_HOME`/PATH and needs no game).
- `./run.sh`: build, copy jar to `~/mindustry-test/data/mods/autobuild.jar`, launch client with
  `-gl 3.3` (required under WSLg; default GL 4.6 crashes).
- `./selftest.sh [map[:water][:auto][:defense][:laser]]` (default `Fortress`): UI self-test via
  `-Dautobuild.selftest=<spec>`; needs a display. Exercises the real dialog/ports/replay/preview/
  build flow (:defense uses its own flow), logs `PASS`/`FAIL`, and writes screenshots under
  `~/mindustry-test/data`. JVM property `-Dautobuild.record=<dir>` records PNG frames; the script
  does not forward it, so invoke Java manually when recording.
- `./servertest.sh <map> <item> <drill> <outputs> <mode> [options]` and
  `./servertest-def.sh <map> <turrets> <ammo|-> [options]`: headless `server.jar` runs stdin
  commands (`abtest`, `abcount`, `abroute`, `abdef`, `abdefcheck`, `abwave`, `abwavecount`; see
  `ServerTest.java` / `ServerDefenseTest.java`) and greps logs. Env overrides: `MEASURE`, `WAVES`,
  `FIGHT`. These scripts do not rebuild/deploy; install the current jar first (e.g. `./deploy.sh`).
- `./deploy.sh`: build and copy the jar to `~/mindustry-test/data/mods/autobuild.jar`,
  `~/mindustry-test/config/mods/autobuild.jar`, and the Windows game mods folder (auto-detected;
  override with `MINDUSTRY_WIN_MODS`).

## Architecture and invariants

- `src/autobuild/plan/`: dependency-free planners and shared helpers: `DrillLayoutPlanner`,
  `DefensePlanner`, `EnemyRoutes`, `GridRouter`, `PowerNetwork`, `StateHeap`.
- `src/autobuild/`: game side. `BuildJob` is the job contract: `settings()` (fills dialog),
  `portKinds()`, `ready()`/`problem()`, `prepare()` (main thread; returns snapshot or null with
  `error` set), `search(snapshot, variantBase, variants, progress)` (planning thread; reports gray
  replay frames), `copyForSearch()` (main-thread copy for the worker). Implementations are
  `DrillFieldJob` and `DefenseJob`. `AutoBuildMod` is UI + state machine and owns the single-daemon
  planner executor. Also `RemotePorts` (ports outside the region), `Port`/`PortKind`/`PlanResult`,
  `Tr`, `ServerTest`/`ServerDefenseTest`, `ClientSelfTest`.
- Settings can be opened before Mindustry content is loaded: keep defaults lazy/content-safe
  (`DrillFieldJob.defaults()`, `DefenseJob.defaults()` guarded by `Blocks.duo == null`) and
  `BuildJob.available(Block)` null-safe (null means unavailable). Validate choices in
  `problem()`/`ready()` and return localized errors instead of NPEs in `prepare()` or search.
- Do not touch the live world or mutable job settings from the planner thread; snapshot on the main
  thread and use `copyForSearch()`. Keep cancellation checks (`DrillLayoutPlanner.CancelledException`,
  `cancelled` flags, thread interrupt) in search loops, and respect replay/preview bounds in
  `AutoBuildMod`: max 120 frames, 50,000 recorded plan entries, 12 kept alternatives.
  `docs/STABILITY.md` records the reasoning; it is a historical 1.3.6 patch report with a stale
  version—`mod.hjson` is canonical.
- Localization: all user-visible text goes through `Tr` with keys `autobuild.<key>` in
  `assets/bundles/bundle.properties` (English) and `bundle_zh_CN.properties` (Chinese); add keys to
  both. Planner failures are returned as key + args (`failureKey`/`failureArgs`) and rendered via
  `autobuild.fail.<key>`; offline tests fall back to readable text without bundles.
