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

## Sprint 3 Unit Test Report


| Metric | Value |
|------|------|
| Total Tests | 11 |
| Passed | 11 |
| Failed | 0 |
| Ignored | 0 |
| Success Rate | 100% |

Evidence screenshot: 
<img width="1880" height="686" alt="Screenshot (370)" src="https://github.com/user-attachments/assets/efc89e9a-bc70-4ef9-bff7-42e24ef3e2c2" />

---

## Sprint 4 Unit Test Report

| Metric | Value |
|------|------|
| Total Tests | 162 |
| Passed | 162 |
| Failed | 0 |
| Ignored | 0 |
| Success Rate | 100% |

Evidence screenshot:
<img width="1890" height="768" alt="Screenshot (369)" src="https://github.com/user-attachments/assets/833bfeae-b350-47bd-8c2b-88d15ac8810f" />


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

## Sprint 3 Coverage Report


| Coverage Type | Percentage |
|---------------|------------|
| Line Coverage | 23% |
| Branch Coverage | 24% |
| Method Coverage | 25% |

Coverage screenshot:

<img width="1920" height="611" alt="Screenshot (368)" src="https://github.com/user-attachments/assets/e262511b-6417-44e4-872e-323052b625cf" />

---

## Sprint 4 Coverage Report



| Coverage Type | Percentage |
|---------------|------------|
| Line Coverage | 80% |
| Branch Coverage | 62% |
| Method Coverage | 83% |

Coverage screenshot:

<img width="1920" height="716" alt="Screenshot (367)" src="https://github.com/user-attachments/assets/fdbc20b8-8d94-48a5-84c5-8907aebfdcde" />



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

## Acceptance Tests for Sprint 3

Closed acceptance tests for Sprint 3 can be accessed using the following link:
[Acceptance Tests for Sprint 3](https://github.com/das-bhaskar/Conco-ordinates/issues?q=is%3Aissue%20label%3A%22Acceptance%20Test%22%20label%3A%22Sprint%203%22%20state%3Aclosed)


## Acceptance Tests for Sprint 4

Acceptance tests for Sprint 4 can be accessed using the following link:
[Acceptance Tests for Sprint 4](https://github.com/das-bhaskar/Conco-ordinates/issues?q=is%3Aissue%20label%3A%22Acceptance%20Test%22%20label%3A%22Sprint%204%22%20state%3Aclosed)


---

# 6.4 System / End-to-End Tests

System tests validate the **complete functionality of the application** by simulating real user interactions. 

For end-2-end tests, Espresso and Compose UI Test were used. The application uses Jetpack Compose for all its ui and Compose generates a semantics tree with the information about the ui components. Since this tree cannot be accessed by Espresso alone, Compose UI Test is used to allow interactions with the components through `testTag` attributes inserted in the production ui components instead of the standard Espresso `Views`. Using these two frameworks eliminates the need for additional third-party dependencies.

---

## E2E Test Scenario 1 – Campus Map Navigation

User Story: **US-1.x**

Steps:

1. Launch application  
2. Display campus map  
3. Switch between campuses  
4. Select building markers  
5. Verify building information panel appears  

Recording evidence:
** INSERT VIDEO OR GIF LINK**
---

## E2E Test Scenario 2 – Building Selection

User Story: **US-1.x**

Steps:

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
**INSERT VIDEO OR GIF**
---

## E2E Test Scenario 3 – Location Detection

User Story: **US-1.x**

Steps:

1. Enable location services  
2. Open application  
3. Detect user location  
4. Display nearby buildings  

Recording evidence:
**INSERT VIDEO**
--

Responsible Team Member(s): Mathieu Pare Vargas

**Note:** The implementation of end-to-end tests was postponed to Sprint 5 due to delays in feature delivery and refactoring work, which made it impossible to complete the end-to-end tests by the planned deadline.

---

# 6.5 Usability Testing

Usability testing is conducted to evaluate how effectively users can interact with the application and complete core navigation and map-related tasks. The objective is to identify usability issues, assess user satisfaction, and gather feedback to guide future UI improvements.

---

# 6.5.1 Metrics

The following usability metrics were used:

| Metric | Description |
|------|-------------|
| Task Completion Time | Time required to complete a task |
| Task success (pass/fail) | How many tasks the user managed to complete on his own |
| User Satisfaction | User feedback rating |

---

# 6.5.2 Tools

For the usability testing, the tools selected were Google Forms and Smartlook. Google Forms was chosen because we can easily make surveys with it. The survey generated was used to gather information about user satisfaction, perceived ease of use, and overall user experience. Here is the link to the survey for the pilot usability testing: https://docs.google.com/forms/d/e/1FAIpQLScLPpaOVhBwPI525HucGDm-aVkg0JOhLYrTnn_lhnom5qB3YA/viewform?usp=sharing&ouid=113467329524683037862

Smartlook was selected because it provides useful usability testing features such as session recording and heatmap visualization, which allow us to observe how users interact with the application. These recordings help identify potential usability issues such as repeated taps, navigation difficulties, or confusion when interacting with the interface.
Several other usability testing tools were also considered during the research phase, but many of them require paid enterprise plans or are primarily designed for web applications. Smartlook was therefore selected because it offers the necessary features for usability analysis while remaining accessible for a student project.

Google doc was used to wrote the tasks for the pilot usability test, here is the link to the questions asked to the user: https://docs.google.com/document/d/1Qel9F4gRMthe9wfyr7IobaJYA9kigjSln9dxfj7tVJM/edit?usp=sharing

---

# 6.5.3 User Group Characteristics / Load Characteristics

The usability testing participants consisted mainly of individuals between 20 and 60 years old who are familiar with using smartphones and mobile applications. Although the application is primarily intended for university students, including participants with different age groups helps evaluate whether the interface is easy to use for a broader range of users.
The participants therefore represent users who may interact with the application when navigating the campus.

---

# 6.5.4 Test Results

## Result for pilot usability testing

| Metric | Result |
|------|------|
| Number of participants | 5 |
| Tasks evaluated for each participants | 8 |
| Overall task success rate | 95% |
| Average task completion time | ≈30 seconds |
| Average user satisfaction (1–10) | 6 |

Evidence screenshots:

There were 5 recording made for 5 different pilot usability tester.
<img width="1276" height="391" alt="image" src="https://github.com/user-attachments/assets/3fc619a0-93bc-44cf-979a-513e5f5a5ff6" />

This is the heatmaps generated from the Pilot usability testing:

Map:

<img width="265" height="568" alt="image" src="https://github.com/user-attachments/assets/9c0129a0-6b27-4fea-8d84-45d77b36bd5a" />


Calendar screen:

<img width="279" height="580" alt="image" src="https://github.com/user-attachments/assets/e2cb577d-75da-4dbb-b382-b03686eecd51" />



Screenshot of first page of summary of pilot usability testing survey's answer

<img width="1067" height="730" alt="image" src="https://github.com/user-attachments/assets/544b4f74-105f-41b7-8bf8-6682617bc87f" />


Link to all the answer for the pilot usability testing: 
https://docs.google.com/spreadsheets/d/12b8gEMC9CB0_pR_UOvmJVTnJ8B2DDGEE8hGQf2BKXmc/edit?usp=sharing


---

# 6.5.5 Analysis and Actions

Based on the usability test results, the following improvements were identified:

| Issue | Improvement |
|------|-------------|
| Campus switch not obvious | Improve button visibility |
| Map interaction unclear | Add visual hints |
| Information panel crowded | Simplify layout |

Pull Requests implementing improvements:

• PR #___  
• PR #___  
• PR #___  

Responsible Team Member(s):

**[Insert Name(s)]**

<img width="781" height="500" alt="Screenshot 2026-04-05 at 23 54 09" src="https://github.com/user-attachments/assets/4f437c62-b197-4220-ba5e-9af3e9ca192a" />
