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