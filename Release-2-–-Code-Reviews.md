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
During the review of this PR, reviewers identified several design, API consistency, and reliability concerns. First, the routing API accepted **raw string values for transport modes**, which could allow invalid inputs and reduce type safety. Reviewers suggested replacing this with a **typed enum or sealed class** to ensure compile-time safety. There was also a **major interface inconsistency**: the new `RouteProvider` interface introduced a suspend-based API that conflicted with the previously approved callback-based interface from earlier PRs, causing merge conflicts and architectural divergence. In the ViewModel logic, reviewers noted that the route calculation could silently **fallback to a hardcoded coordinate** when a start location was unavailable, which could mislead users. Finally, some business logic relied on **hardcoded UI strings** (e.g., `"Your position"`) to determine behavior, which is fragile and breaks if labels change or become localized.


#### Resolutions Implemented
These issues were resolved by aligning the `RouteProvider` implementation with the previously approved interface to maintain **API consistency across the codebase** and rebasing the branch on top of the merged PRs. Transport modes were refactored to use a **strongly typed representation (enum/sealed class)** instead of raw strings. The route calculation logic was updated to **return early when a valid start location is missing**, allowing the UI to notify the user rather than silently substituting coordinates. Additionally, the fragile string comparison was replaced with a **dedicated boolean state field (e.g., `isCurrentLocation`)**, making the logic more robust and localization-safe.


---

## Pull Request #267 – Event Search Feature

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/267

### Overview
This pull request implemented the search functionality that allows users to search for campus events and locations.

## Issues Identified During Code Review

**Inefficient Filtering Implementation**

During code review, team members identified that the search implementation filtered the full list of events every time a character was entered by the user. This approach could lead to performance issues when processing larger datasets.

**Code Duplication**

Reviewers also discovered duplicated filtering logic across multiple classes.

### Resolution

To improve performance, a debounce mechanism was introduced so that filtering operations occur less frequently while the user types.

Additionally, the duplicated filtering logic was extracted into a reusable helper function. This reduced code duplication and simplified future maintenance.

### Code Review Participation

Several team members participated in the review process and suggested improvements to the filtering logic and structure before approving the pull request.

---

## Pull Request #167 – Favorites Feature Implementation

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/167

### Overview
This pull request implemented functionality allowing users to mark and manage favorite campus locations and events.

## Issues Identified During Code Review

**Violation of Repository Architecture**

Reviewers identified that database operations were being performed directly within UI classes. This violated the repository architecture used in the project.

**Missing Error Handling**

The code did not include sufficient handling for potential failures during database write operations.

### Resolution

Database operations were moved to the `LocationRepository` class to maintain proper architectural layering and separation of responsibilities.

Additional error handling mechanisms were implemented to ensure that database failures would not cause application crashes.

### Code Review Participation

The pull request was reviewed by multiple team members who provided feedback regarding architectural design and error handling before approving the merge.

---

## Pull Request #150 – Unit Testing Improvements

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/150

### Overview
This pull request expanded the unit testing suite to improve test coverage and validate the processing of event and location data.

## Issues Identified During Code Review

**Insufficient Edge Case Testing**

Reviewers observed that several edge cases were not covered by the existing tests, including scenarios such as empty event lists and invalid coordinates.

**Test Data Readability**

Mock test data used in the unit tests was difficult to interpret and maintain.

### Resolution

Additional test cases were implemented to cover the missing edge scenarios. Mock data was also reorganized into clearer and reusable test fixtures, improving readability and maintainability of the test suite.

### Code Review Participation

Team members reviewed the added tests and provided suggestions to improve clarity and coverage before the pull request was merged.

---

## Team Collaboration in Code Reviews

All team members actively participated in the code review process during Release 2. Each pull request was reviewed by at least one additional team member before merging. The team used code reviews to identify potential bugs, improve code quality, ensure adherence to architectural patterns, and maintain consistent coding standards throughout the project.

This collaborative review process significantly improved the reliability, readability, and maintainability of the project’s codebase.