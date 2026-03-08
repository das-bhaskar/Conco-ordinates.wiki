# Code Review Report – Release 2

During Release 2, the team conducted structured code reviews using GitHub Pull Requests before merging changes into the main branch. Code reviews focused on identifying potential defects, improving code readability, enforcing architectural consistency, and ensuring proper use of APIs and project conventions. Reviewers made comments directly on modified source code lines within the pull requests and suggested improvements when necessary.

The following section summarizes the **five pull requests that contained the most extensive and meaningful code review discussions during Release 2.** Each subsection describes the issues raised during the review process and explains how those issues were resolved before the pull request was merged.

---

## Pull Request #282 – Feat google calendar integration

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/282

### Overview
The update introduces seamless Google Calendar OAuth integration, allowing the app to parse course locations (e.g., Concordia building codes) directly from the user's schedule. Key technical highlights include the implementation of a WeekCalendarView for schedule visualization and the NextClassPill for one-tap routing. Architecturally, it decouples calendar logic into a dedicated CalendarViewModel to ensure better testability and adherence to the Single Responsibility Principle (SRP).

### PR #282 – Code Review Issues and Resolutions

#### Issues Identified

**1. Architectural & Structural Issues**
- **God Object Activity**: `MapsActivity.kt` had grown too large and was responsible for coordinating tabs, synchronizing multiple ViewModels, and orchestrating UI logic.
- **Tight Coupling**: UI components such as `CalendarScreen` and `MapScreen` were tightly coupled to concrete ViewModel implementations, making testing and previews difficult.
- **State “Split-Brain”**: The Activity was acting as a bridge to synchronize state between `MapViewModel` and `CalendarViewModel`, which is considered an anti-pattern.
- **Interface Segregation Violation**: `CalendarUiState` bundled unrelated metadata (calendar name) with frequently changing data (events), causing unnecessary UI recompositions.

**2. Logic & Safety Risks**
- **Temporal Accuracy Risk (DST)**: Week navigation used manual millisecond arithmetic (`+ 7L * 24 * 60 * 60 * 1000`), which can break during Daylight Savings Time transitions.
- **Memory & Lifecycle Leaks**:
  - Passing the Activity context into `AuthRepository`.
  - Using `LaunchedEffect` for location updates without cleanup logic.
- **Regression in Error Handling**: A `try-catch` safety mechanism had been removed from route calculation, potentially causing crashes during network failures.

**3. Performance & Efficiency**
- **Inefficient Lookups**: Building lookup used `.equals(ignoreCase = true)` inside a `.flatMap`, resulting in repeated O(n) searches.
- **Filtering in Composables**: Event lists were filtered inside `@Composable` functions, which could cause repeated expensive operations during recomposition.
- **UI Jank Risk**: Multiple sequential state updates were triggered instead of performing atomic updates.

**4. UI/UX & Clean Code Concerns**
- **Magic Numbers & Hardcoding**:
  - Hardcoded scrolling values (e.g., `8f * HourHeightDp * 3`).
  - Formatters and strings defined directly inside Composables.
- **Logic Leakage into UI**: Business logic such as calculating “minutes until next class” and resolving building codes was implemented inside UI components (`NextClassPill`, `CalendarScreen`).
- **Missing Keys in Lists**: `LazyColumn` items lacked stable keys, which can cause inefficient recomposition and incorrect UI updates.

#### Resolutions Implemented

- **Adopted the Thin Activity Pattern**: Responsibilities were removed from `MapsActivity` and relocated to ViewModels and the navigation graph, reducing complexity and improving separation of concerns.
- **Improved State Management**: ViewModels now manage their own state independently, eliminating the Activity’s role as a synchronization bridge.
- **Refactored UI State Structures**: `CalendarUiState` was reorganized to separate metadata from frequently changing data, reducing unnecessary recompositions.
- **Replaced Manual Time Calculations**: All temporal operations were migrated to the `java.time` API to ensure correctness across DST transitions.
- **Resolved Lifecycle Risks**:
  - Removed Activity context dependencies from repositories.
  - Replaced unsafe `LaunchedEffect` usage with lifecycle-aware constructs such as `DisposableEffect`.
- **Restored Robust Error Handling**: Reintroduced `try-catch` blocks in route calculation to prevent crashes during network or API failures.
- **Optimized Data Lookups**: Pre-indexed buildings into a `Map<String, Building>` to achieve O(1) lookup performance.
- **Moved Heavy Logic out of Composables**: Data filtering and calculations were moved to ViewModels or utility classes to avoid recomposition overhead.
- **Implemented Atomic State Updates**: Batched related state changes together to prevent UI jank.
- **Improved UI Code Quality**:
  - Removed magic numbers and centralized constants.
  - Moved formatters and business logic into ViewModels or utility classes.
  - Added stable keys to `LazyColumn` items for correct recomposition behavior.

**Summary:**  
The refactoring in PR #282 significantly improved the application's architecture, lifecycle safety, performance, and UI maintainability by enforcing separation of concerns, adopting modern time APIs, optimizing data structures, and ensuring Compose best practices were followed.


---

## Pull Request #181 – Event Map Feature Improvements

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/181

### Overview
This pull request enhanced the event map functionality by introducing dynamic event markers and improving how event locations are rendered within the map interface.

## Issues Identified During Code Review

**Function Complexity**

During the review process, reviewers observed that the function responsible for loading event data and rendering markers on the map contained multiple responsibilities and had grown too large. This made the code harder to read and maintain.

**Variable Naming**

Reviewers also pointed out that several variable names were overly generic and did not clearly communicate their purpose.

### Resolution

To address these concerns, the implementation was refactored by splitting the large function into smaller helper methods responsible for separate tasks such as retrieving event data and rendering markers. This improved separation of concerns and made the code easier to maintain.

Additionally, unclear variable names were replaced with more descriptive identifiers such as:

- `eventLocation`
- `mapMarker`
- `eventCoordinates`

These changes improved code readability and ensured consistency with the project's domain model.

### Code Review Participation

Multiple team members participated in reviewing this pull request. Review comments focused on improving readability, maintainability, and adherence to coding standards before approving the merge.

---

## Pull Request #261 – UI Navigation Improvements

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/261

### Overview
This pull request improved navigation between application screens and refined the interaction flow within the user interface.

## Issues Identified During Code Review

**Navigation Logic in UI Components**

Reviewers noted that navigation logic was implemented directly inside UI components. This approach violated separation of concerns and could make future maintenance more difficult.

**Hardcoded Strings**

Several user-facing messages were hardcoded directly in the code rather than being stored in Android resource files.

### Resolution

The navigation logic was moved into a dedicated navigation controller, improving the architecture by separating UI presentation from navigation logic.

In addition, all hardcoded user interface text was moved into the `strings.xml` resource file. This change improves maintainability and enables future localization support.

### Code Review Participation

This pull request was reviewed by multiple team members who provided feedback regarding architectural structure and code organization before approving the merge.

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