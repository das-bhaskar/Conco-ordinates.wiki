During Release 3, the team conducted structured code reviews using GitHub Pull Requests before merging changes into the main branch. Code reviews focused on identifying potential defects, improving code readability, enforcing architectural consistency, ensuring thread safety, and maintaining compliance with SonarCloud quality gates. Reviewers made comments directly on modified source code lines within the pull requests and suggested improvements when necessary.

The following section summarizes the **five pull requests that contained the most extensive and meaningful code review discussions during Release 3.** Each subsection describes the issues raised during the review process and explains how those issues were resolved before the pull request was merged.

---

## Pull Request #388 – feat(indoor): implement Epic 4 indoor navigation (US-4.1 to US-4.6)

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/388

### Overview
This PR implements the full Epic 4 indoor navigation feature set (US-4.1 through US-4.6), covering room search with floor auto-switching, A* shortest-path rendering on `IndoorMapCanvas`, accessibility mode with `TransferPreference`, POI icons on the floor map, cross-floor navigation via `CrossFloorNavigator`, and a complete indoor→outdoor→indoor journey state machine orchestrated by `IndoorJourneyHandler`. The implementation introduced 30,828 lines across 54 changed files, making it the largest and most architecturally complex PR in the project's history.

### Issues Identified
The review identified issues across every layer of the architecture. The most critical structural concern was the pervasive use of global singletons: `BuildingEntrances`, `CrossFloorNavigator`, and `IndoorStepBuilder` were all implemented as Kotlin `object` declarations, each hiding dependencies on Android context or static state that made them impossible to unit test. Reviewers flagged that `BuildingEntrances.initialize(this)` in `MapsActivity.onCreate` represented a hidden dependency link between the Activity and the logic layer.

Thread safety was a recurring problem: the floor cache in `IndoorRepository` used a plain `MutableMap` that was vulnerable to concurrent writes from `Dispatchers.IO` coroutines, and `CampusRepo.getAllBuildings()` used an unsynchronized nullable field that could trigger multiple redundant `flatMap` calls under parallel access.

Logic correctness issues included distance calculations throughout the codebase using raw normalized 0.0–1.0 coordinates without scaling by the building's physical dimensions in metres, producing mathematically skewed path costs for non-square buildings such as the Hall Building (70m × 120m footprint). The room-search prefix matching bug (where "H-8" incorrectly matched "H-258") was a functional correctness issue that had been fixed in this PR. Also, `IndoorJourneyHandler` called `CampusRepo.getAllBuildings()` directly, making its functions stateful and impure.

In the UI layer, the `IndoorMapCanvas` composable was overloaded with pan/zoom mathematics, coordinate transforms, and all drawing logic in one body, causing full recompositions on every gesture frame. Five independent `AnimatedVisibility` guards for different bottom-sheet overlays in `IndoorNavScreen` could simultaneously evaluate to true, causing cards to stack and obscure interactive buttons. Distance label computation was done inside the Composable, making it untestable without a UI runner. Two identical `when` branches in `IndoorNavViewModel` duplicated the route-completion state update, and the `NavigationOverlay` used a disproportionate button weight ratio (1.6f vs 1f) that caused the EXIT button to become too small to tap comfortably on smaller devices.

SonarCloud flagged complexity violations in `CrossFloorNavigator.navigate` and `IndoorOutdoorRouter.buildRoute`, both of which had grown into God Methods, and identified unreachable null checks in the routing logic.

### Resolutions Implemented
The team resolved the architectural issues by converting `BuildingEntrances`, `CrossFloorNavigator`, and `IndoorStepBuilder` from singletons into injectable classes. `IIndoorRepository` was extracted as a pure Kotlin interface so that all logic-layer classes could depend on the abstraction rather than the Android-specific implementation, enabling pure-JVM tests with a fake. The `IndoorRepository` cache was replaced with `ConcurrentHashMap`, and the `CampusRepo.getAllBuildings()` property was converted to a `lazy(LazyThreadSafetyMode.SYNCHRONIZED)` delegate. `IndoorJourneyHandler` was made pure by removing the internal `CampusRepo` call and requiring the building list as an explicit parameter.

The distance accuracy issue was resolved by introducing `IndoorBuildingConfig.BuildingDims`, which stores real-world width/height per building; both `IndoorPathfinder.h()` and `CrossFloorNavigator`'s path-cost loop now multiply normalized coordinates by these dimensions before computing Euclidean distance.

The `IndoorMapCanvas` was restructured by extracting `IndoorMapState` as a dedicated class responsible for pan/zoom math and coordinate transforms. Drawing responsibilities were split into `DrawScope` extension functions (`drawFloorRooms`, `drawNavigationPath`, `drawPointsOfInterest`). The five `AnimatedVisibility` blocks were replaced with a single prioritised `activeOverlay` enum driving one `Crossfade`, resolving the overlay stacking risk. Distance label formatting was moved to a `distanceLabel` computed property on `IndoorNavUiState`. The duplicate `when` branches were merged into a single `isLast -> { … }` condition. Button weights in `NavigationOverlay` were equalized to `1f` each to satisfy accessibility touch-target guidelines. The `IndoorJourneyPhase` sealed class was extended with an abstract `canGoBack: Boolean` property, allowing the UI to bind declaratively to back-navigation eligibility without switching on phase types.

---

## Pull Request #390 / #398 – Poi v3 / feat: final outdoor POI implementation (Epic 5)

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/390

Actual merged PR (due to merge conflicts) by squashing:
https://github.com/das-bhaskar/Conco-ordinates/pull/398

### Overview
This PR implements Epic 5 outdoor POI discovery and directions, introducing a full `POIRepository` / `POIViewModel` stack backed by the Google Places Nearby Search REST API. New files include a `POI` domain model with a `POICategory` enum, a `PlacesPOIRepository` REST implementation, `POIUiState` sealed class, `POIComponents` for category filter chips, `MapPOIOverlay` as a Facade insertion point, and `POIMarkers` for map-level markers. The PR was ultimately closed due to merge conflicts and squashed into PR #398, which was merged into main.

### Issues Identified
Collaborators identified a mix of SonarCloud violations, architectural coupling issues, and functionality concerns. The `PlacesPOIRepository` used the deprecated `URL.readText()` for network requests, which Android discourages. The base URL string was hardcoded inside a private method rather than extracted to a companion object constant, and the Haversine distance logic was inlined in the repository class instead of being isolated in a utility. Firing one HTTP request per `POICategory` member was flagged as potentially taxing on both the user's data quota and the Google API quota.

`MapPOIOverlay` was identified as a God Composable, handling all `POIUiState` branches in a single body. `POIMarkers` accepted the entire `POIViewModel` instead of only the data it needed, breaking the Interface Segregation Principle and preventing Compose Previews. `MapScreen` was manually routing location updates to `poiViewModel.onLocationUpdated()` in its own event handler, adding unwanted coordination logic to the screen layer. The `POIViewModel.Factory` was directly coupled to `PlacesPOIRepository` by accepting an API key rather than the repository interface, preventing test injection. An unused `indoorRepo` was being instantiated via `remember` directly inside a Composable, which violates the rule against repository instantiation in the UI layer.

In `POIComponents`, the `formatDistance` helper function was embedded in a UI file and used raw string interpolation rather than string resources, making it unreachable by unit tests and non-localizable.

### Resolutions Implemented
The `URL.readText()` was replaced with a more robust `openConnection().getInputStream()` pattern. The base URL was extracted to a companion object constant. The Haversine logic was moved into a dedicated `LocationUtils` class in the logic package, making it independently testable and reusable across the codebase.

`MapPOIOverlay` was decomposed into branch-specific composables (`POIBrowsePanel`, `POISelectionPanel`, `POILoadingPanel`, `POIErrorPanel`, `POIEmptyPanel`), each with a single responsibility. `POIMarkers` was refactored to accept `POIUiState` and a callback lambda rather than the full ViewModel. `MapScreen` was updated to consume a grouped `PoiActions` data class rather than individual lambdas, keeping the screen body clean and reducing wiring errors. The `POIViewModel.Factory` was updated to accept a `POIRepository` interface directly, with `PlacesPOIRepository` instantiated in `MapsActivity`. The unused `remember { IndoorRepository(...) }` block was removed from the Composable. `formatDistance` was relocated to the logic package and updated to reference string resources. The `PlacesPOIRepository` was updated to accept an injected `CoroutineDispatcher` (defaulting to `Dispatchers.IO`) so tests can substitute a `StandardTestDispatcher`. A stable `key = { it.name }` was added to the `LazyRow` items call in `POIComponents` to prevent unnecessary recompositions.

---

## Pull Request #421 – added building info to the popup

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/421

### Overview
This PR adds a building information panel to the existing map building popup, replacing the non-functional "Save" button with a toggling "Info" button. Tapping it expands an inline panel using `AnimatedVisibility` and `animateContentSize`, displaying a description, opening hours, wheelchair accessibility, and underground tunnel access status for all 60 Concordia buildings. A prominent "X" `IconButton` was overlaid on the building photo, providing a clear dismiss affordance from any popup state. The `Building` data class was extended with four new nullable/defaulted fields, ensuring backward compatibility, and all 60 building records in `campuses.json` were updated with the new fields.

### Issues Identified
The primary architectural concern raised by the reviewer was that `showInfo`, the boolean controlling the expanded/collapsed state of the info panel, was owned as local `remember` state inside the `BuildingInfoPopup` composable. Because the parent had no visibility into this state, it was impossible for the overlay dismissal flow, back-gesture handling, and UI tests to reliably determine or reset the info panel's expansion state as the component evolved. The reviewer recommended hoisting this state to the parent or incorporating it into `BuildingUiState` to keep it aligned with the rest of the screen's event flow.

A data correctness issue was also identified: the EV building's `hasTunnelAccess` field was set to `false` in the JSON, but the building is in fact connected to the underground tunnel network.

A SonarCloud warning was flagged against the `BuildingInfoPopup` composable function itself, indicating a code quality issue that needed to be resolved before the quality gate could pass.

### Resolutions Implemented
The `showInfo` state was hoisted out of the composable and wired into the shared UI state and event flow, ensuring the parent can observe and reset the info panel's expansion alongside other overlay state. This aligned the component with the screen-level state management pattern used throughout the rest of the application.

The `hasTunnelAccess` data entry for the EV building in `campuses.json` was corrected to `true`. The SonarCloud warning on the composable was resolved in a follow-up commit. After these changes, SonarCloud reported 0 new issues, 0 security hotspots, and 100% coverage on new code, allowing the PR to pass all checks and be merged.

---

## Pull Request #384 – Few Tests for Increased Coverage

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/384

### Overview
This PR added supplementary unit and UI tests targeting small logic and state classes, with the goal of improving overall project coverage after the test debt introduced by Epic 4. The original submission included Compose UI tests for `BuildingInfoPopup` and `NavigationOverlay`, as well as unit tests for `NavigationState` and `ResolvedCalendarEvent.destinationBuildingCode`.

### Issues Identified
The reviewer identified that several of the submitted Compose UI tests were failing in CI. More critically, a structural issue was flagged: the project's end-to-end testing strategy uses Maestro (a device-level runner), not Compose test APIs. Writing Espresso/Compose UI tests was therefore inconsistent with the established testing architecture and created a framework conflict that could mislead future contributors into adding more Compose tests.

### Resolutions Implemented
The failing Compose UI tests were removed. The author replaced them with two new pure JVM test classes — `CalendarStateTest` and `TravelModeTest` — targeting small logic and state objects that can be verified without a device or emulator. The author clarified in the PR discussion that these tests complement Maestro rather than compete with it: Maestro handles end-to-end user flows while these JVM tests cover edge cases, regression guards, and rapid feedback on state machine logic. With the flaky tests removed and the new JVM tests confirmed passing by both the owner and a second reviewer, the quality gate passed and the PR was merged.

---

## Pull Request #301 – feat: implement modular active navigation with polygon arrival logic

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/301

### Overview
This PR implements the full active navigation feature set, replacing the static map view with a dynamic, state-aware navigation experience. Core additions include a decoupled `NavigationEngine` and `MapViewModel` architecture, Google Directions API integration for real-time turn-by-turn instructions, automatic route regeneration every 15m, polygon-based building arrival detection, dynamic camera bearing control with a manual recenter override, and a custom `NavigationOverlay` with a maroon instruction card and a bottom action bar. A `NavigationState` data class was introduced to carry all navigation-related UI state, isolating it from the broader map state.

### Issues Identified
Reviewers identified three significant issues. First, the "Destination Reached" `AlertDialog` was present in two places simultaneously — inside `NavigationOverlay` and again in `MapScreen` — meaning both would render at the same time when `hasArrived` became true, causing them to visually stack.

Second, the `calculateBearing` function returned a hardcoded `0f` when no target point more than 12m ahead was found. In practice, this caused the map camera to snap abruptly back to North precisely during the final approach, which was the most sensitive moment in the navigation flow from a user experience perspective.

Third, `NavigationOverlay` accepted the entire `MapViewModel` as a parameter rather than the single piece of data it actually needed. Passing a full ViewModel reference into a UI composable breaks MVVM by giving the view uncontrolled access to the full application state, and it makes the composable untestable in isolation.

An unsafe cast `navigationEngine as CampusNavigationEngine` was also flagged: if any other implementation of `NavigationEngine` was injected (such as a mock during testing), this would throw a `ClassCastException` at runtime.

### Resolutions Implemented
The duplicate `AlertDialog` in `MapScreen` was removed, leaving the arrival dialog exclusively inside `NavigationOverlay` where the navigation state is managed. 

The `calculateBearing` function was updated to accept the current `bearing: Float` as a parameter. When no valid forward target is found (during the final approach), the function now returns the last stable bearing instead of resetting to `0f`, eliminating the jarring camera snap.

The `MapViewModel` parameter was removed from `NavigationOverlay`; the composable now accepts only `destinationName: String`, matching the principle that UI components should receive pre-computed values rather than data sources. The comment incorrectly describing the arrival threshold as "15 meters" while the code used 50m was corrected to match the actual implementation. These changes, combined with the `NavigationState` separation and the empty lambda fix for `onStartNavigation`, satisfied both reviewers, and the PR was approved and merged.

---

## Pull Request #306 – acceptance test issues addressed

Pull Request Link:
https://github.com/das-bhaskar/Conco-ordinates/pull/306

## Overview

This PR addressed several Release 3 acceptance-test issues across shuttle routing, Google Calendar authentication, and live ETA updates. It consolidated fixes for routing bugs, implemented stronger error handling for calendar connection failures, introduced a reactive minute-based heartbeat for live updates, and improved shuttle-related route rendering and state behavior.

## Issues Identified

During review, the main issues were around correctness, reactivity, and state consistency. The existing ETA display behavior was too static, which meant time-sensitive UI such as the next-class countdown and route durations could become stale. Shuttle routing also had correctness issues, including route rendering and stop-selection behavior that did not always reflect the user’s live position. Review also highlighted that authentication failures for Google Calendar were not being surfaced robustly enough to the UI. In addition, some route and shuttle-state updates could produce flicker or inconsistent intermediate states, and there were concerns about when shuttle-specific UI should appear for routes that were actually walking-only.

## Resolutions Implemented

These issues were resolved by strengthening both the routing architecture and the UI state model. The PR introduced a `RouteSegment` structure so the system could represent mixed-mode routes more clearly, and updated the shuttle provider to compose Walk → Shuttle → Walk legs into a single route object. A global minute ticker was introduced so that view models could reactively update ETA-related UI every minute instead of relying on static strings. `RouteData` was updated to track raw duration values in seconds, enabling accurate live recalculation. Error propagation for Google Calendar failures was improved through explicit error-state handling, allowing the UI to present failures safely. Shuttle-specific UI visibility was also refined so that shuttle cards appear only when a shuttle ride is actually part of the route. These changes addressed both correctness and user-facing consistency.