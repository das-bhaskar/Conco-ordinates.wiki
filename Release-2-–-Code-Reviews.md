# Code Review Report – Release 2

During Release 2, the team conducted structured code reviews using GitHub Pull Requests before merging changes into the main branch. Code reviews focused on identifying potential defects, improving code readability, enforcing architectural consistency, and ensuring proper use of APIs and project conventions. Reviewers made comments directly on modified source code lines within the pull requests and suggested improvements when necessary.

The following section summarizes the **five pull requests that contained the most extensive and meaningful code review discussions during Release 2.** Each subsection describes the issues raised during the review process and explains how those issues were resolved before the pull request was merged.

---

## Pull Request #282 – Feat google calendar integration

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/282

### Overview
The update introduces seamless Google Calendar OAuth integration, allowing the app to parse course locations (e.g., Concordia building codes) directly from the user's schedule. Key technical highlights include the implementation of a WeekCalendarView for schedule visualization and the NextClassPill for one-tap routing. Architecturally, it decouples calendar logic into a dedicated CalendarViewModel to ensure better testability and adherence to the Single Responsibility Principle (SRP).

#### Issues Identified
During the review of PR #282, several architectural, safety, performance, and UI design issues were identified. The main concern was that `MapsActivity.kt` had evolved into a “God Object,” coordinating UI orchestration, ViewModel synchronization, and navigation logic, while UI components were tightly coupled to concrete ViewModels. There were also logic and safety risks such as manual millisecond calculations for date navigation (which could fail during Daylight Savings Time), potential memory leaks from passing Activity context to repositories, unsafe lifecycle handling with `LaunchedEffect`, and removed error handling that could cause crashes during network failures. Performance issues were also flagged, including inefficient building lookups, filtering large datasets inside `@Composable` functions, and multiple sequential state updates that could cause UI jank. Additionally, several UI and code quality problems were noted, such as magic numbers, hardcoded formatters inside Composables, business logic leaking into UI components, and missing stable keys in `LazyColumn`.


#### Resolutions Implemented

These issues were resolved by adopting the **Thin Activity pattern**, moving orchestration logic out of `MapsActivity` into ViewModels and the navigation layer to improve modularity and testability. State management was restructured to remove the Activity as a synchronization bridge, and `CalendarUiState` was refactored to reduce unnecessary recompositions. Manual time calculations were replaced with the `java.time` API to ensure temporal correctness. Lifecycle and memory safety were improved by removing Activity context dependencies and using lifecycle-aware Compose effects. Error handling for route calculations was restored to prevent crashes. Performance was improved by pre-indexing buildings for O(1) lookups and moving heavy filtering logic out of Composables. Finally, UI code quality was enhanced by removing magic numbers, relocating business logic to ViewModels/utilities, implementing atomic state updates, and adding stable keys to list components.

---

## Pull Request #267 – feat(shuttle): implement US-2.6, US-2.7, US-2.8 – Concordia Shuttle Service

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/267

### Overview
This PR introduces full Concordia Shuttle Service support into the navigation flow by adding a dedicated shuttle transport mode that intelligently routes users between the SGW and Loyola campuses. The implementation features time-based availability logic that calculates next departure times and disables navigation during off-hours, supported by a data-driven schedule stored in a JSON file to allow for easy updates without code modifications. Architecturally, the update maintains modularity by introducing dedicated repositories and services to handle proximity detection—highlighting the nearest stop to the user in green—and rendering real-road polylines via the Google Directions API. Key UI enhancements include a dynamic ShuttleStatusCard and automated direction badge updates, ensuring the map and directions popup provide accurate, real-time feedback on shuttle availability and routing.

#### Issues Identified 
During the review of this PR, several issues related to architecture, design patterns, and performance were identified. The codebase contained tightly coupled components where services and networking clients were directly instantiated inside classes such as `MapViewModel` and `ShuttleRouteProvider`, violating the Dependency Inversion Principle and making unit testing difficult. There were also MVVM architecture violations where UI components directly accessed repositories and business logic was partially implemented in the ViewModel instead of service layers. Additionally, the shuttle proximity calculation used a simple flat-plane distance formula, which is inaccurate for geographic coordinates. The codebase also contained redundancy where `ShuttleRouteProvider` duplicated much of the functionality already implemented in `GoogleRouteProvider`, and there was a potential race condition caused by sequential state updates that could lead to UI flickering.

#### Resolutions Implemented
These issues were resolved by refactoring the architecture to use **constructor-based dependency injection**, allowing services such as `ShuttleService`, `ShuttleRepo`, and `OkHttpClient` to be injected and easily mocked during testing. The MVVM structure was reinforced by making UI components purely presentational while the `MapViewModel` exposes the required UI state, and by moving business logic into the `ShuttleService`. The proximity detection algorithm was improved by replacing the flat-plane calculation with the **Haversine-based distance computation** using `SphericalUtil.computeDistanceBetween` for accurate geographic distance measurement. Redundant networking logic was eliminated by applying the **delegation pattern**, allowing `ShuttleRouteProvider` to reuse the existing `GoogleRouteProvider`. Finally, sequential state updates were consolidated into a single **atomic state update**, ensuring consistent UI state changes and preventing race conditions or visual flickering.

---

## Pull Request #181 – feat: implement outdoor directions UI and location-based routing selection

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/181

### Overview
This PR significantly matures the outdoor navigation ecosystem by implementing a smart dual-input navigation header that supports predictive building search, real-time GPS synchronization, and a bidirectional location swap feature. To enhance spatial clarity, the system introduces context-aware routing visualizations with distinct polyline styles for various transport modes and a "Map Focus Mode" that dims background elements to highlight active routes. A critical technical addition is the sophisticated camera padding and content offset logic, which programmatically shifts the map's logical center to ensure that destination pins and route paths remain fully visible above the semi-transparent "glass" directions popup. Collectively, these updates—ranging from target building highlighting to automatic route recalculation—provide a seamless transition between campus-level browsing and precise, turn-by-turn building navigation.

#### Issues Identified 
In the code reviews for this PR, collaborators identified several critical risks regarding architectural consistency, logic fragility, and user transparency. A primary concern was the introduction of a new RouteProvider interface that utilized asynchronous coroutines, which created a direct conflict with the legacy callback-based pattern established in earlier approved merges. Reviewers also flagged a "silent failure" in the routing logic where the system would default to hardcoded coordinates if a starting point wasn't found, leaving the user unaware of the error. Furthermore, the use of raw string comparisons (e.g., checking for the string "Your position") and "magic strings" for transport modes was criticized for being type-unsafe and prone to breaking during future app localization or refactoring.


#### Resolutions Implemented
To resolve these issues, the team successfully transitioned the codebase to Kotlin Coroutines (suspend functions), justifying the shift by demonstrating how structured concurrency within the viewModelScope allows for automatic task cancellation and prevents "callback hell." The team addressed the silent failure by implementing an early return pattern that triggers a user-facing snackbar notification—"Please set a starting point"—whenever a route cannot be properly initialized. To eliminate fragile logic, hardcoded string checks were replaced with a more robust data model involving enums and dedicated boolean flags (like isCurrentLocation) within the UI state. Finally, the branch was rebased to ensure the new interface was applied consistently across all mapping and navigation modules.

---

## Pull Request #167 – Migrate to Jetpack Compose, MVVM, and JSON-based Data Layer

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/167

### Overview
This PR highlights massive architectural refactor modernizes the campus navigation project by transitioning from legacy XML layouts and imperative logic to a reactive, state-driven system built on Jetpack Compose and MVVM. By replacing hard-coded Kotlin data with a centralized campuses.json and a singleton CampusRepo, the system achieves superior scalability and separation of concerns, while the new MapViewModel now independently manages location processing, campus detection, and 15m proximity-based building highlighting. The UI has been completely rebuilt into stateless, lifecycle-aware components that utilize a LaunchedEffect heartbeat for continuous GPS tracking, ensuring the map reacts dynamically to real-time user movement. Ultimately, this refactor eliminates previous threading crashes and background dispatcher errors by ensuring all UI state updates occur strictly on the Main thread through Compose’s reactive state management, resulting in a more stable, modular, and maintainable codebase.

#### Issues Identified 
In the code reviews for this PR, collaborators identified several critical issues concerning geofencing accuracy, asynchronous safety, and documentation standards. A primary concern involved the campus detection logic, which was criticized for being too restrictive by only checking if a coordinate fell within specific building polygons rather than a broader institutional perimeter. From a technical stability standpoint, reviewers flagged a significant risk in the location tracking logic where the lack of an failure listener on the asynchronous GPS task could cause the UI to hang indefinitely if the service failed. Furthermore, the team noted a need for better maintainability through the use of standardized documentation formats and recognized the ongoing difficulty of unit testing classes that remained tightly coupled to Android-dependent location services.

#### Resolutions Implemented
To resolve these issues, the project was introduced with a more robust asynchronous handling pattern by attaching an addOnFailureListener to the location task, ensuring the UI receives a null result instead of hanging during GPS failures. The team also transitioned toward better coding standards by adopting KDoc comments for function-level documentation, which facilitates automated documentation generation. While the architectural challenge of Android-dependent logic was acknowledged as a known constraint for current unit testing, the introduction of a dedicated LocationProvider interface was praised for making end-to-end testing more feasible. These adjustments, combined with the refined campus detection logic, ensure the application is more resilient to real-world sensor failures and easier for the team to maintain and test.

---

## Pull Request #276 – New branch fallback

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/276

### Overview
This pull request introduces a robust error-handling and user-feedback framework for the navigation module, specifically designed to mitigate failures within the Google Directions API. By replacing silent failures and potential crashes with resilient stability, the system now gracefully handles scenarios where a route cannot be calculated—such as network timeouts, API quota limits, or unavailable paths for specific transport modes. The implementation utilizes try-catch blocks within Kotlin Coroutines to prevent application instability, while simultaneously providing clear, actionable feedback to the user through UI indicators like "Route unavailable" messages. This ensures that the application state remains consistent by atomically clearing stale map polylines and updating the interface to reflect the current service status, providing a professional and reliable navigation experience even during service interruptions.

#### Issues Identified 
In the code reviews for this PR, the primary concerns centered on UI component bloat, runtime stability, and improper logic placement. The reviewer noted that the DirectionsInfoPopup had become a "heavy" component, accumulating too much internal complexity which threatened future maintainability and debugging efforts. A critical safety risk was also identified regarding the use of "Bang-Bang" operators on UI state strings; both the reviewer and automated SonarQube scans flagged this as a high-risk pattern that could cause immediate application crashes if data was momentarily null. Additionally, the "Start" button's clickability logic was criticized for being too "intelligent," forcing the UI layer to perform complex business calculations to determine if a route was valid.

#### Resolutions Implemented
The resolution focused on transforming the DirectionsInfoPopup from a fragile, logic-heavy component into a stable and modular UI by prioritizing null safety and architectural decoupling. To prevent the application crashes flagged by reviewers and SonarQube, the dangerous "Bang-Bang" operators (!!) were eliminated in favor of safe conditional rendering, ensuring that the error UI only attempts to display routeErrorMessage when it is non-null. The "heavy" function was streamlined by delegating specialized tasks to sub-components like TransportModeToggle and LocationRow, while the complex business logic previously used to determine if the "Start" button should be clickable was simplified into a single, reactive isModeInvalid check. This move effectively shifted the "thinking" away from the UI, allowing the component to remain a "dumb" observer of the state provided by the ViewModel, which now independently handles the validation of transport modes and route availability.

---

## Pull Request #156 – Test Coverage Report

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/156

### Overview
This pull request modernizes the project’s CI/CD pipeline by integrating JaCoCo (Java Code Coverage) into the Android build process. The primary goal is to shift from manual, opaque testing to a transparent "Feedback Loop" where code coverage metrics are automatically generated and reported during GitHub Actions workflows. Key technical updates include the configuration of custom Gradle tasks to filter out auto-generated code and the transition to inline PR reporting, ensuring the team can monitor the health of their business logic directly within the development conversation.

#### Issues Identified
Reviewers identified several critical gaps in the initial implementation that hindered both the accuracy and visibility of the coverage reports. The primary issue was a "Visibility Gap": the system only uploaded raw artifacts, forcing developers to manually download and unzip large folders to view results, which violated the team’s "Definition of Done." Technical concerns were also raised regarding "Stale Data," as the report initially relied on bundled .jar files rather than direct build directories, risking reports that didn't reflect the most recent code changes. Furthermore, the "Noise-to-Signal Ratio" was high because the coverage percentage was being diluted by auto-generated files from Hilt, Dagger, and Compose, which do not contain actual business logic.

#### Resolutions Implemented
To address these concerns, the team implemented a fully automated PR feedback loop by replacing artifact uploads with the madrapps/jacoco-report action; this now parses the XML data and posts a summary table directly in the PR comments. To ensure "Report Accuracy," the build.gradle.kts was refactored to point directly to compiled Java and Kotlin class directories (intermediates/javac and tmp/kotlin-classes) instead of static archives. Finally, a robust File Filter was integrated to exclude Hilt factories, members injectors, and other generated boilerplate. These changes—combined with ensuring that test and jacocoTestReport tasks run sequentially—guarantee that the team receives a precise, real-time reflection of their actual test coverage with every commit.