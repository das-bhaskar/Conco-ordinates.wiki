# 8. Code Review Report – Release 2

For Release 2, the team conducted structured code reviews through GitHub Pull Requests. Code reviews were used to identify potential bugs, detect incorrect API usage, improve code readability, and enforce good programming practices. Each pull request was reviewed by at least one other team member before being merged into the main branch.

The following section highlights the five pull requests with the most extensive code review discussions during Release 2.

---

## Pull Request #181 – Event Map Feature Improvements

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/181

### Overview
This pull request improved the event map functionality by adding dynamic event markers and refining the rendering of event locations on the map interface.

### Issues Identified During Code Review

**Long Function Complexity**

During the code review, reviewers pointed out that the function responsible for loading map events was too long and mixed multiple responsibilities.

Suggested improvement:
Split the function into smaller helper methods responsible for separate tasks such as retrieving event data and rendering map markers.

Resolution:
The logic was refactored into smaller helper methods responsible for retrieving event data and rendering markers on the map.

**Poor Variable Naming**

Several variable names were considered unclear and did not accurately describe their purpose.

Suggested improvement:
Rename generic variables with more descriptive names such as:

- eventLocation
- mapMarker
- eventCoordinates

Resolution:
Variable names were updated to improve readability and maintain consistency with the project’s domain model.

---

## Pull Request #261 – UI Navigation Improvements

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/261

### Overview
This pull request improved navigation between different screens in the application and refined the user interface interaction flow.

### Issues Identified During Code Review

**Navigation Logic in UI Layer**

The initial implementation placed navigation logic directly in the UI components.

Suggested improvement:
Move navigation handling to a dedicated navigation controller to maintain proper separation of concerns.

Resolution:
Navigation logic was moved into a separate navigation controller class, improving architecture and maintainability.

**Hardcoded Strings**

Several user interface strings were hardcoded directly in the source code.

Suggested improvement:
Move user-facing text into Android resource files.

Resolution:
Hardcoded strings were moved into the strings.xml resource file to improve maintainability and support future localization.

---

## Pull Request #267 – Event Search Feature

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/267

### Overview
This pull request introduced search functionality allowing users to search for campus events and locations.

### Issues Identified During Code Review

**Inefficient Filtering Logic**

The search implementation filtered the entire list of events every time the user typed a character.

Suggested improvement:
Introduce input debouncing to limit how often the filtering logic runs.

Resolution:
A debounce mechanism was implemented to reduce unnecessary filtering operations and improve performance.

**Code Duplication**

Reviewers noticed that event filtering logic was duplicated across multiple classes.

Suggested improvement:
Extract filtering logic into a shared utility method.

Resolution:
Filtering logic was moved into a reusable helper function to reduce duplication and simplify maintenance.

---

## Pull Request #167 – Favorites Feature Implementation

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/167

### Overview
This pull request implemented the ability for users to save favorite campus locations and events.

### Issues Identified During Code Review

**Architecture Violation**

The initial implementation accessed the database directly from UI classes.

Suggested improvement:
Follow the repository architecture pattern and move database operations to the repository layer.

Resolution:
Database access logic was moved into the LocationRepository class to maintain proper architectural separation.

**Missing Error Handling**

The code did not properly handle possible failures during database write operations.

Suggested improvement:
Add error handling to prevent potential application crashes.

Resolution:
Exception handling and validation checks were added around database operations.

---

## Pull Request #150 – Unit Testing Improvements

Pull Request Link:  
https://github.com/das-bhaskar/Conco-ordinates/pull/150

### Overview
This pull request expanded the project’s unit test suite to improve reliability and validate map data processing.

### Issues Identified During Code Review

**Missing Edge Case Tests**

The original unit tests did not cover certain edge cases such as empty event lists or invalid coordinates.

Suggested improvement:
Add additional tests for edge cases.

Resolution:
Additional unit tests were implemented to verify these scenarios.

**Poor Readability of Mock Data**

Mock data used in tests was difficult to understand.

Suggested improvement:
Organize mock data into reusable test fixtures.

Resolution:
Mock data structures were reorganized into clearer reusable fixtures, improving test readability.

---

## Team Participation in Code Reviews

All team members participated in the code review process during Release 2. Each pull request was reviewed by at least one additional team member before merging. Code review discussions focused on:

- identifying potential bugs
- improving code readability
- enforcing architectural patterns
- reducing code duplication
- improving test coverage

This collaborative review process helped ensure that new features integrated into the system maintain a high level of code quality.