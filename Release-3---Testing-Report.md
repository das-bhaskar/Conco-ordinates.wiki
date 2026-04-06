# Sprint 5-6 – Testing Report (Release 3)

This section describes the testing strategy and testing results for **Release 3**, which corresponds to **Sprint 5 and Sprint 6** of the project.

The objective of this testing report is to demonstrate that the implemented features have been validated through multiple testing levels:

• Unit Testing  
• Test Code Coverage  
• Acceptance Testing  
• System / End-to-End Testing  
• Usability Testing  

The application is implemented using **Kotlin and Jetpack Compose**.  
Testing is performed using the following tools:

| Category | Tool |
|--------|------|
| Unit Testing | JUnit4 |
| End-to-End Testing | Maestro |
| Code Coverage | JaCoCo / SonarQube |
| Usability Testing | Smartlook and Google Form |

---

# 6. Testing Plan and Report

---

# 6.1 Unit Testing

Unit testing is performed to validate the correctness of individual components of the application in isolation.

The project uses **JUnit4** for implementing unit tests. Tests are executed locally using **Android Studio’s test runner** and through **Gradle test tasks**.

Unit tests focus primarily on validating the application's **business logic and data manipulation components** rather than UI rendering behavior.

---

## Tools Used

| Tool | Purpose |
|-----|------|
| JUnit4 | Primary unit testing framework |
| Android Studio Test Runner | Executes tests locally |
| Gradle Test Tasks | Generates test reports |

---

## Relevant Units Tested

The following components are tested using unit tests. All tests are pure JVM tests located in test and require no Android device or emulator to run.

### ViewModel Logic
Responsible for managing application state and mediating between the UI and business logic layers.

| Test Class | Production Class Tested |
|---|---|
| `MapViewModelTest` | `MapViewModel` — search handling, navigation state transitions, shuttle status updates |
| `MapViewModelStateTest` | `MapViewModel` — UI state correctness across location and building updates |
| `CalendarViewModelTest` | `CalendarViewModel` — calendar loading, account selection, and error state handling |
| `POIViewModelTest` | `POIViewModel` — POI loading, category filtering, and UI state machine |

### Business Logic Classes
Responsible for application logic decoupled from the UI layer.

| Test Class | Production Class Tested |
|---|---|
| `NavigationEngineTest` / `NavigationEngineAdditionalTest` | `CampusNavigationEngine` — route stepping, bearing calculation, arrival detection |
| `NavigationStateTest` | `NavigationState` — state data class correctness and copy semantics |
| `MapManagerTest` / `MapManagerCompanionAdditionalTest` | `MapManager` — polygon containment, campus detection helpers |
| `MapInteractionHandlerTest` / `MapInteractionHandlerAdditionalTest` | `MapInteractionHandler` — building tap handling, search field routing |
| `ShuttleServiceTest` | `ShuttleService` — nearest stop selection, availability calculation |
| `ShuttleRouteProviderTest` | `ShuttleRouteProvider` — route delegation and multimodal route assembly |
| `SearchProviderTest` / `SearchProviderAdditionalTest` / `SearchProviderFormatsTest` | `HybridSearchProvider` — building search, indoor room search, display name formatting |
| `SearchResultBehaviorTest` | `SearchResult` sealed class — `displayName` and `coordinates()` polymorphism |
| `LocationResolverTest` | `LocationResolver` — address parsing and campus coordinate resolution |
| `LocationUtilsTest` / `LocationUtilsAdditionalTest` | `LocationUtils` — Haversine distance, bearing math |
| `DateUtilsTest` | `DateUtils` — event time formatting, week boundary calculations |
| `CalendarProviderTest` | `GoogleCalendarProvider` — event parsing and calendar filtering |
| `CalendarPreferencesTest` | `SharedPrefsCalendarPreferences` — preference read/write logic |
| `TravelModeTest` | `TravelMode` — enum correctness and mode mapping |
| `POIUtilsTest` | `POIUtils` — POI marker hue mapping per category |
| `DispatcherProviderTest` | `DefaultDispatcherProvider` — dispatcher property correctness |
| `IndoorPathfinderTest` | `IndoorPathfinder` — A\* correctness, accessible-only filtering, no-path edge cases |
| `IndoorStepBuilderTest` | `IndoorStepBuilder` — turn instruction generation, step merging, distance scaling |
| `IndoorJourneyHandlerTest` | `IndoorJourneyHandler` — journey phase transition logic, pure function correctness |
| `IndoorOutdoorRouterTest` / `IndoorOutdoorRouterAdditionalTest` / `IndoorOutdoorRouterEdgeCasesTest` | `IndoorOutdoorRouter` — single-floor, cross-floor, and multi-building route assembly |
| `CrossFloorNavigatorTest` / `CrossFloorNavigatorAdvancedTest` / `CrossFloorNavigatorPreferenceFallbackTest` | `CrossFloorNavigator` — elevator/escalator/staircase path selection, transfer preference filtering |
| `IndoorRoomResolverTest` / `IndoorRoomResolverDefaultsTest` | `IndoorRoomResolver` — room-to-node resolution, label matching, fallback behaviour |
| `TransferPreferenceTest` | `TransferPreference` — enum value mapping and filtering predicates |
| `GoogleRouteProviderTest` / `RouteProviderTest` / `RouteProviderAdditionalTest` | `GoogleRouteProvider` — route parsing, error handling, mock response handling |

### Repository and Data Layer
Responsible for loading, caching, and providing domain data.

| Test Class | Production Class Tested |
|---|---|
| `CampusRepoTest` / `CampusRepoAdditionalTest` | `CampusRepo` — campus parsing, building lookup, polygon data integrity |
| `CampusDataTest` / `CampusDataModelsAdditionalTest` | `Campus` / `Building` data models — center calculation, outline mapping |
| `ShuttleRepoTest` / `ShuttleRepoAdditionalTest` | `ShuttleRepo` — schedule JSON parsing, stop data retrieval |
| `IndoorRepositoryTest` | `IndoorRepository` — floor loading, cache key correctness, parser delegation |
| `IndoorJsonParserTest` | `IndoorJsonParser` — full floor JSON parsing including rooms, nodes, edges, POIs |
| `IndoorBuildingConfigTest` / `IndoorBuildingConfigDimsTest` | `IndoorBuildingConfig` — floor lists, building dimensions, `hasIndoorMap` lookups |
| `BuildingEntrancesTest` / `BuildingEntrancesAdditionalTest` | `BuildingEntrances` — JSON parsing, nearest-entrance selection, `forBuilding` lookup |
| `BuildingNameProviderTest` / `BuildingNameProviderAdditionalTest` | `BuildingNameProvider` — building code to name resolution |
| `AuthRepositoryTest` | `AuthRepository` — token storage and retrieval logic |
| `POITest` / `POIRepositoryAdditionalTest` | `POI` domain model and `POIRepository` interface contract |
| `PlacesPOIRepositoryTest` | `PlacesPOIRepository` — Nearby Search response parsing, category deduplication |

### UI Models and State Classes
Responsible for aggregating UI data and modelling screen state.

| Test Class | Production Class Tested |
|---|---|
| `BuildingUiStateTest` | `BuildingUiState` — default values and copy semantics |
| `IndoorJourneyStateTest` | `IndoorJourneyPhase` sealed class — `canGoBack` per phase, state machine transitions |
| `IndoorModelsTest` / `IndoorEnumsTest` | `RoomType`, `NodeType`, `IndoorRoom`, `IndoorNode`, `IndoorEdge` — enum parsing, `fromRaw` factories |
| `SearchUiStateTest` | `SearchUiState` — field defaults and state update correctness |
| `ParsedLocationTest` / `ParsedLocationPropertiesTest` | `ParsedLocation` — coordinate and label properties |
| `CalendarStateTest` | `CalendarUiState` — state field defaults |
| `CalendarEventTest` | `CalendarEvent` — event data model correctness |
| `ResolvedCalendarEventTest` / `ResolvedCalendarEventAdditionalTest` | `ResolvedCalendarEvent` — building code extraction and urgency calculation |
| `ShuttleModelsTest` | `ShuttleStop`, `ShuttleSchedule` — data model fields and parsing |
| `LocationProviderTest` | `LocationProvider` interface contract |

### Analytics and Telemetry
| Test Class | Production Class Tested |
|---|---|
| `AnalyticsRegistryTest` | `AnalyticsRegistry` — provider registration and dispatch |
| `NoOpAnalyticsProviderTest` | `NoOpAnalyticsProvider` — no-op contract correctness |
| `MockCalendarProviderAdditionalTest` | Mock contract validation for `CalendarProvider` |

---

## Components Not Suitable for Unit Testing

Certain components depend on the Android framework, a physical device, or a graphical rendering environment and cannot be exercised in pure JVM unit tests.

| Component | Reason | Alternative Testing Method |
|---|---|---|
| Jetpack Compose UI components (`IndoorMapCanvas`, `NavigationOverlay`, `BuildingInfoPopup`, `MapPOIOverlay`, etc.) | Require a Compose rendering environment and semantics tree; cannot be instantiated in a JVM test | Maestro end-to-end tests |
| `MapsActivity` | Depends on Android `ComponentActivity` lifecycle, `setContent`, and view model delegation | Maestro end-to-end tests |
| `IndoorNavViewModel` | Extends `AndroidViewModel` and holds an `Application` reference; cannot be constructed without an Android runtime | Verified through full flow Maestro tests |
| `TrueLocationProvider` | Wraps `FusedLocationProviderClient`, which requires Google Play Services on a real or emulated device | End-to-end tests with simulated GPS coordinates in Maestro |
| `CampusMap` / `CampusToggle` composables | Embed a live `GoogleMap` SDK view; map rendering requires GPU and Google Play Services | Maestro end-to-end tests |
| Multi-gesture map interactions (pinch-to-zoom, drag-to-pan on `IndoorMapCanvas`) | Require a touch-capable graphical surface | Maestro end-to-end tests |
| `IndoorNavScreen` full navigation flow | Depends on coroutine-driven `StateFlow` updates rendered live in Compose | Maestro end-to-end tests (US-4.2 recording) |
| Navigation between Activity screens and deep-link flows | Depend on the Android Navigation component and back-stack | Maestro end-to-end tests |

---

## Sprint 5 Unit Test Report


| Metric | Value |
|------|------|
| Total Tests | 167 |
| Passed | 164 |
| Failed | 3 |
| Ignored | 0 |
| Success Rate | 97% |

Evidence screenshot: 
<img width="781" height="500" alt="Screenshot 2026-04-05 at 23 54 09" src="https://github.com/user-attachments/assets/4f437c62-b197-4220-ba5e-9af3e9ca192a" />
---

## Sprint 6 Unit Test Report

| Metric | Value |
|------|------|
| Total Tests | 626 |
| Passed | 626 |
| Failed | 0 |
| Ignored | 0 |
| Success Rate | 100% |

Evidence screenshot:

<img width="1892" height="790" alt="Screenshot (421)" src="https://github.com/user-attachments/assets/ad84a16f-56bb-4f49-88ca-e2739ce0e1f7" />


---

# 6.2 Test Code Coverage 

Code coverage is used to measure how much of the application code is executed during testing.

Coverage is measured using the following tools:

| Tool | Purpose |
|-----|------|
| JaCoCo | Generates code coverage reports |
| SonarQube | Provides advanced coverage analysis and quality metrics |

The following metrics are reported:

• **Line / Statement Coverage**  
• **Branch Coverage**  
• **Function / Method Coverage**

---

## Sprint 5 Coverage Report


| Coverage Type | Percentage |
|---------------|------------|
| Line Coverage | 80% |
| Branch Coverage | 62% |
| Method Coverage | 82% |

Cove
<img width="1920" height="562" alt="Screenshot (423)" src="https://github.com/user-attachments/assets/97018780-0653-4c1b-a85a-62f2069d2d82" />
rage screenshot:



---


## Sprint 5 Coverage Report



| Coverage Type | Percentage |
|---------------|------------|
| Line Coverage | 84% |
| Branch Coverage | 70% |
| Method Coverage | 89% |

Coverage screenshot:



<img width="1920" height="528" alt="Screenshot (424)" src="https://github.com/user-attachments/assets/114e6db0-7f48-4f02-94eb-cee3161b9534" />


---

# 6.3 Acceptance Testing

Acceptance testing ensures that the implemented features satisfy the **product owner's expectations and the acceptance criteria defined in the user stories**.

Each acceptance test is documented as a **GitHub issue labeled `acceptance-test`**.

Each acceptance test includes:

• Description of the feature  
• Acceptance criteria  
• Step-by-step validation  
• Product owner feedback  

When a feature is demonstrated to the product owner, the acceptance criteria are validated step-by-step.

If the feature satisfies the requirements, the product owner **signs off by commenting on the issue**.

If improvements are required, the product owner leaves feedback for further iterations.

---

## Acceptance Tests for Sprint 5

Closed acceptance tests for Sprint 5 can be accessed using the following link:
[Acceptance Tests for Sprint 5](https://github.com/das-bhaskar/Conco-ordinates/issues?q=is%3Aissue%20state%3Aclosed%20label%3A%22Acceptance%20Test%22%20label%3A%22Sprint%205%22)


## Acceptance Tests for Sprint 6

Acceptance tests for Sprint 6 can be accessed using the following link:
[Acceptance Tests for Sprint 6](https://github.com/das-bhaskar/Conco-ordinates/issues?q=is%3Aissue%20state%3Aclosed%20label%3A%22Acceptance%20Test%22%20label%3A%22Sprint%206%22)


