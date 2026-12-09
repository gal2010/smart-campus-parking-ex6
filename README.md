# Smart Campus Parking - Exercise 6 Submission

## Team Details
* **Student 1:** Gal Florenthal | 212589469
* **Student 2:** Segev Morag | 212981906
* **Student 3:** Yaakov Fumm
* **GitHub Repository:** [https://github.com/gal2010/smart-campus-parking-ex6](https://github.com/gal2010/smart-campus-parking-ex6)
* **Course:** 61756 - Software Engineering Methods, Braude College of Engineering, Karmiel

## 4-Layer System Architecture
* **Layer 1 (`ocsf.*`) + Layer 2 (`braude-ocsf-plus`):** Standalone reusable communication framework (untouched from Ex5).
* **Layer 3 (`parking-common` + `parking-server`):** Immutable `Serializable` DTO records and solved MySQL Optimistic Locking server (untouched from Ex5).
* **Layer 3 (`parking-client` -> `ParkingClientService`):** Decoupled async client gateway exposing `CompletableFuture` methods (`subscribeZoneAsync`, `reserveSpotAsync`, `releaseSpotAsync`) with zero MySQL and zero JavaFX imports.
* **Layer 4 (`parking-client` -> `il.ac.braude.parking.client.ui`):** Modern JavaFX 25 GUI styled with AtlantaFX 3.0.0 (`PrimerLight` / `PrimerDark`), designed with Gluon Scene Builder 25 (`parking-board.fxml`), enforcing strict ECB separation and `Platform.runLater(...)` thread safety.

## Build & Run Instructions
1. Execute `ex6/sql/schema.sql` on MySQL 8.0+ (port `3306`) to initialize `smart_campus_parking.parking_spots`.
2. Open `ex6/pom.xml` in IntelliJ IDEA Ultimate (BellSoft Liberica Full JDK 25, Language level `SDK default` / `25`) and click **Sync All Maven Projects** (`Ctrl + Shift + O`).
3. Run JUnit 5 suites: `OcsfPlusFrameworkTest` (1/1), `ParkingServerIntegrationTest` (5/5), `ParkingClientServiceTest` (2/2), and `ParkingBoardControllerTest` (5/5).
4. Live multi-window demo (`Run -> Run...`): Start `1. SmartCampusServer (Port 5555)`, then launch `2. JavaFX Client - Student 1 (S-1001)` and `3. JavaFX Client - Student 2 (S-2002)` (plus optional `4. Legacy ConsoleClient` for CLI + GUI interoperability).

## Thread Safety & AI Verification Summary
* **Non-Blocking UI (`TODO 1 & 2`):** Replaced blocking network calls with `CompletableFuture` chains so the JavaFX Application Thread remains responsive.
* **Thread Confinement (`TODO 3`):** Wrapped `onSpotUpdated` live pushes in `Platform.runLater(...)`, verified empirically via `Platform.isFxApplicationThread()` in `test03`.
* **Conflict UX & Clean Shutdown (`TODO 4`):** Handled `ResponseStatus.CONFLICT` with user-visible feedback + quiet table reload, and wired `onWindowClose()` to `service.disconnect()`.
* **AI Workflows:** Used AI for JavaFX thread-safety review (`TODO 3`) and to generate the server-crash UI resilience test (`test05`).

## Verification Checklist
- [x] `OcsfPlusFrameworkTest` (1/1) - PASSED
- [x] `ParkingServerIntegrationTest` (5/5) - PASSED
- [x] `ParkingClientServiceTest` (2/2) - PASSED
- [x] `ParkingBoardControllerTest` (5/5, including AI-generated `test05`) - PASSED

**Total: 13/13 tests GREEN** (`mvn test` from `ex6/`, verified on 3 consecutive runs). Layers 1-3 (`braude-ocsf-plus`, `parking-common`, `parking-server`) have **zero changes** compared to the starter commit.

## AI Workflow Records
* [`docs/ai-workflows/AI_Workflow_1_ThreadSafety_Review.md`](docs/ai-workflows/AI_Workflow_1_ThreadSafety_Review.md) - prompt + JavaFX thread-confinement diagnosis (TODO 3).
* [`docs/ai-workflows/AI_Workflow_2_ServerCrash_Test.md`](docs/ai-workflows/AI_Workflow_2_ServerCrash_Test.md) - prompt + generated `test05_serverCrashUpdatesBadgeAndDisablesButtons` (TODO 5).

## Commit History (one commit per stage)
The git tag `before-todo3-fix` marks the state used to capture the `test03` THREADING BUG failure before TODO 3 was fixed.


## Bonus: Live CLI + GUI Interoperability (Station 6, step 4)
With both JavaFX windows open (S-1001 Light / S-2002 Dark) and A-01 reserved by S-1001, the legacy Ex5 `ConsoleClientApp` ran `sub ZONE_A` and `release A-01 S-1001`. Both JavaFX windows flipped A-01 back to green `AVAILABLE` (v3) in real time via `[LIVE PUSH]`, with no click and no code change in the server - proving that the console client and the GUI share the same Layer 3 protocol.
