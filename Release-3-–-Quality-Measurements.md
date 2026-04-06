Quality measurements are recorded at the end of each sprint to evaluate and improve the overall quality of the **Conco-ordinates** codebase. The following metrics are tracked as required:
- Size
- Duplication
- Documentation
- Complexity
- Technical debt
- Security vulnerabilities
- Code convention violations

Automated CI and static analysis tools (GitHub Actions and SonarQube/SonarCloud) are used to collect and monitor these metrics.

---

## Sprint 5 Quality Measurements

Sprint 5 focused on implementation of core functionality along with improving system stability through increased test coverage.

Quality data was collected using:
- GitHub Actions (CI)
- SonarQube / SonarCloud static analysis

| Metric | Sprint 5 Observation |
|------|----------------------|
| Size(LOC) | 13499 |
| Duplication | 0.0 % |
| Documentation | 8.4 % |
| Complexity | 480 |
| Technical Debt | 5h 46m |
| Security Vulnerabilities | 0 |
| Code Convention Violations | 34 |

CI and static analysis results are available here:
https://github.com/das-bhaskar/Conco-ordinates/actions

---


## Sprint 6 Quality Measurements

Sprint 6 was the largest feature sprint in the project's history, delivering Epic 4 (full indoor navigation) and Epic 5 (outdoor POI discovery), which together accounted for over 30,000 raw lines of additions across 54 changed files. The scale of new code caused an immediate 14-point drop in overall test coverage from approximately 88% to 74.25%, which triggered multiple review-driven test and refactoring cycles. By the end of the sprint, coverage recovered to 82.23%. SonarCloud Quality Gate passed on all final merged states, reporting 0 new issues, 0 security hotspots, and 0.0% duplication on new code.

Quality data was collected using:
- GitHub Actions (CI)
- SonarQube / SonarCloud static analysis

| Metric | Sprint 6 Observation |
|------|----------------------|
| Size (LOC) | 20,143 |
| Duplication | 0.0 % |
| Documentation | 14.7 % |
| Complexity | 1,005 |
| Technical Debt | 6h 05m |
| Security Vulnerabilities | 0 |
| Code Convention Violations | 33 |

CI and static analysis results are available here:
https://github.com/das-bhaskar/Conco-ordinates/actions

---

## Pull Requests Addressing Issues (Sprint 6)

The following pull requests addressed code quality issues identified by SonarCloud static analysis and code review during this sprint.

| Issue Type | PR | Description |
|------------|-----|-------------|
| Complexity / Technical Debt | PR #388 | SonarCloud detected cognitive complexity violations in `CrossFloorNavigator.navigate` and `IndoorOutdoorRouter.buildRoute`. Both methods exceeded the allowed complexity threshold. Extracted helper methods (`buildSingleFloorRoute`, `buildCrossFloorRoute`, `buildMultiBuildingRoute`, `buildAdjacencyList`) to bring complexity within limits. |
| Code Convention / Technical Debt | PR #388 | SonarCloud flagged the use of `.equals()` with `ignoreCase` instead of the idiomatic Kotlin `==` operator with `.lowercase()`. Also flagged redundant non-null checks on variables already guaranteed to be non-null, and an unused variable (`defaultStart`) cluttering local scope. All were corrected. |
| Technical Debt / Code Smells | PR #388 | Duplicate `when` branches in `IndoorNavViewModel` executing identical state update code were flagged as a maintainability risk. Merged into a single `isLast -> { … }` branch. An unused Composable parameter (`onConfirmExit`) in `IndoorJourneyDialogs` and an assigned-but-never-read `errorMsg` variable were identified and removed or wired to the supporting text field. |
| Code Convention / Maintainability | PR #390 | SonarCloud flagged Unicode variable names (`φ1`, `φ2`, `Δφ`, `Δλ`) in `PlacesPOIRepository`'s Haversine implementation as encoding violations. Renamed to ASCII equivalents (`phi1`, `phi2`, `deltaPhi`, `deltaLambda`). The deprecated `URL.readText()` network call and a hardcoded base URL inside a private method were also corrected. |
| Technical Debt / Testability | PR #390 | `PlacesPOIRepository` used a hardcoded `Dispatchers.IO` dispatcher, making coroutine-based unit testing impossible. Refactored to accept an injected `CoroutineDispatcher` via the constructor (defaulting to `Dispatchers.IO`), enabling use of `StandardTestDispatcher` in tests. |
| Code Smells / SonarCloud | PR #421 | SonarCloud raised a warning on the `BuildingInfoPopup` composable function. A data correctness issue (EV building's `hasTunnelAccess` incorrectly set to `false`) was identified during code review. Both were corrected; the final SonarCloud scan reported 0 new issues, 0 security hotspots, and 100% coverage on new code. |
| Code Convention / MVVM Violation | PR #301 | SonarCloud identified 3 new issues in the initial navigation implementation. Code review also flagged that `NavigationOverlay` accepted a full `MapViewModel` reference instead of a plain `String` parameter, violating MVVM layer boundaries. The ViewModel reference was replaced with a plain `destinationName: String` parameter. |

---

## Refactoring Actions and Code Quality Improvements

The following refactoring actions were performed to address technical debt, reduce complexity, improve testability, and resolve issues detected by SonarCloud static analysis.

| Refactoring Area | Link to Change | Issue Identified | Action Taken | Impact on Code Quality |
|------------------|----------------|------------------|--------------|------------------------|
| Architecture / DIP | [IIndoorRepository.kt – commit 2b8ce94](https://github.com/das-bhaskar/Conco-ordinates/pull/388/commits/2b8ce94) | All logic-layer classes depended directly on the Android-specific `IndoorRepository`, making them impossible to unit test without an Android runtime. | Extracted `IIndoorRepository` as a pure Kotlin interface. `CrossFloorNavigator`, `IndoorOutdoorRouter`, and `IndoorRoomResolver` were updated to accept the interface. | Logic-layer classes can now be exercised with a lightweight fake in pure JVM tests, decoupled from the Android framework. |
| Architecture / Singleton Removal | [BuildingEntrances.kt – commit 5d28fbd](https://github.com/das-bhaskar/Conco-ordinates/pull/388/commits/5d28fbd) | `BuildingEntrances` was a global `object` requiring `Context.initialize()`, creating a hidden static dependency and making it impossible to supply mock entrance data in tests. | Converted to a regular `class` injectable via the constructor. `BuildingEntrances.default` factory preserved for call-sites not yet migrated. | Eliminated the hidden static dependency and enabled test injection of controlled entrance data without the Android framework. |
| Thread Safety | [IndoorRepository.kt – commit 762e516](https://github.com/das-bhaskar/Conco-ordinates/pull/388/commits/762e516) | The floor-plan cache used a plain `MutableMap`, which is not safe for concurrent writes from multiple `Dispatchers.IO` coroutines calling `getFloor` simultaneously. | Replaced `mutableMapOf` with `java.util.concurrent.ConcurrentHashMap`. | Eliminated the race condition on cache writes without introducing `Mutex` overhead. |
| DRY / Single Source of Truth | [IndoorBuildingConfig.kt – commit 762e516](https://github.com/das-bhaskar/Conco-ordinates/pull/388/commits/762e516) | Available floor numbers per building were duplicated across `SearchProvider`, `IndoorRoomResolver`, and `MapsActivity`. Adding a new floor required synchronizing three separate locations. | Extracted `IndoorBuildingConfig` as the single authoritative registry for floor lists, building dimensions, and `hasIndoorMap` checks. All callers now delegate to this object. | Adding a new building or floor now requires a change in exactly one place, satisfying OCP and eliminating the duplication SonarCloud would otherwise flag. |
| Complexity Reduction | [IndoorOutdoorRouter.kt – commit 5d28fbd](https://github.com/das-bhaskar/Conco-ordinates/pull/388/commits/5d28fbd) | `buildRoute` handled three routing scenarios inline, exceeding SonarCloud's cognitive complexity threshold and producing a failing quality gate. | Decomposed the method into three private strategy methods (`buildSingleFloorRoute`, `buildCrossFloorRoute`, `buildMultiBuildingRoute`) with a dispatcher `when` at the entry point. | Brought cognitive complexity within SonarCloud's allowed limits; each routing case is independently readable and testable. |
| SRP / Testability | [LocationUtils.kt – commit 72a04cc](https://github.com/das-bhaskar/Conco-ordinates/pull/390/commits/72a04cc) | The Haversine distance calculation was embedded inside `PlacesPOIRepository`, mixing networking concerns with geometric computation and preventing the formula from being reused or tested in isolation. | Extracted `haversineMeters` into a dedicated `LocationUtils` class in the logic package, using ASCII variable names to resolve SonarCloud encoding violations. | Distance logic is now independently unit-testable, reusable across the codebase, and free of the encoding violations that caused SonarCloud failures. |

