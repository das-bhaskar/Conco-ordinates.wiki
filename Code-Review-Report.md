# Code Reviews

This section presents the **most significant pull requests with extensive code reviews** for each release.  
The reviews focused on improving **code quality, maintainability, correctness, and best practices**.

Review discussions addressed issues such as:

- Potential bugs
- Incorrect API usage
- Complex or difficult-to-read code
- Long functions
- Poor variable naming
- Lack of error handling
- Bad coding practices

Reviewers left **inline comments directly on specific lines of code**, providing suggestions that were addressed before merging.

---

# Release 1 – Code Reviews

## PR #XX – Outdoor Directions Feature
**Pull Request:**  
https://github.com/ORG/REPO/pull/XX

### Reviewed Code Snippets
- https://github.com/ORG/REPO/pull/XX/files#diff-XXXXXR45-R60  
- https://github.com/ORG/REPO/pull/XX/files#diff-XXXXXR102-R120  

### Issues Identified
- Large method responsible for **building and displaying map routes**
- Missing **null checks** when retrieving building coordinates
- Hardcoded **transportation mode values**

### Review Discussion
Reviewers pointed out that the routing logic was tightly coupled with UI rendering logic, making the code difficult to maintain and test.

### Resolution
- Extracted routing logic into a **DirectionsService class**
- Added **input validation and null checks**
- Introduced an **enum for transportation modes**

---

## PR #XX – Building Selection UI
**Pull Request:**  
https://github.com/ORG/REPO/pull/XX

### Reviewed Code Snippets
- https://github.com/ORG/REPO/pull/XX/files#diff-XXXXXR30-R75

### Issues Identified
- UI logic contained **duplicate code for handling building selection**
- Poor variable naming (`b`, `temp`, etc.)

### Review Discussion
Reviewers suggested refactoring duplicated logic into reusable functions and improving variable naming for readability.

### Resolution
- Extracted shared logic into **handleBuildingSelection()**
- Renamed variables to descriptive names such as `selectedBuilding`

---

## PR #XX – Shuttle Service Integration
**Pull Request:**  
https://github.com/ORG/REPO/pull/XX

### Reviewed Code Snippets
- https://github.com/ORG/REPO/pull/XX/files#diff-XXXXXR120-R160

### Issues Identified
- Incorrect comparison of **shuttle departure times**
- Potential **edge case when no shuttle is available**

### Review Discussion
The reviewer noted that the algorithm could return incorrect results when the current time is later than the last shuttle of the day.

### Resolution
- Fixed time comparison logic
- Added fallback handling when **no upcoming shuttle is available**

---

# Release 2 – Code Reviews

## PR #XX – Course Schedule Integration
**Pull Request:**  
https://github.com/ORG/REPO/pull/XX

### Reviewed Code Snippets
- https://github.com/ORG/REPO/pull/XX/files#diff-XXXXXR50-R90

### Issues Identified
- Direct API calls inside UI components
- Lack of error handling when API request fails

### Review Discussion
Reviewers recommended separating **data retrieval from UI logic** to improve architecture and testability.

### Resolution
- Introduced a **ScheduleService class**
- Added **error handling and logging for API failures**

---

## PR #XX – Next Class Detection
**Pull Request:**  
https://github.com/ORG/REPO/pull/XX

### Reviewed Code Snippets
- https://github.com/ORG/REPO/pull/XX/files#diff-XXXXXR80-R110

### Issues Identified
- Inefficient loop scanning entire schedule list
- Complex nested conditional statements

### Review Discussion
Reviewers suggested simplifying the logic by sorting classes by start time and selecting the next upcoming class.

### Resolution
- Implemented sorting by class start time
- Replaced nested conditionals with cleaner comparison logic

---

# Reviewer Participation

To ensure **collaborative code quality improvement**, all team members participated in reviewing pull requests.

| Team Member | Review Contributions |
|--------------|----------------------|
| Member 1 | Reviewed API integration and error handling |
| Member 2 | Reviewed UI components and interaction logic |
| Member 3 | Reviewed routing algorithms and navigation logic |
| Member 4 | Reviewed architecture and refactoring suggestions |

---

# Example of a Direct Line Review Link

GitHub allows linking directly to the **exact lines where a review occurred**.

Example format:
