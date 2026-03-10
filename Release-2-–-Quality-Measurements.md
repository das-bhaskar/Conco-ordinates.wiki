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

## Sprint 3 Quality Measurements

Sprint 3 focused on implementation of core functionality along with improving system stability through increased test coverage.

Quality data was collected using:
- GitHub Actions (CI)
- SonarQube / SonarCloud static analysis

| Metric | Sprint 3 Observation |
|------|----------------------|
| Size(LOC) | 7830 |
| Duplication | 0.0 % |
| Documentation | 10.7 % |
| Complexity | 205 |
| Technical Debt | 13m |
| Security Vulnerabilities | 0 |
| Code Convention Violations | 4 |

CI and static analysis results are available here:
https://github.com/das-bhaskar/Conco-ordinates/actions


## Pull Requests Addressing Issues (Sprint 3)

The following pull requests addressed code quality issues identified during code reviews.

| Issue Type | PR | Description |
|------------|-------------|-------------|
|  Technical Debt | PR #166 | Refactor `RouteProvider` interface to a functional interface to improve maintainability.  |
| Technical Debt / Code Convention | PR #167 | Addressed multiple code quality issues including removing unused imports, deleting unused private methods, removing commented-out code, and refactoring an interface to a functional interface to improve maintainability and code readability. |
| Technical Debt | PR #169 | Highlighted multiple code smells by removing unused function parameters (`context`, `onDismiss`) from `BuildingInfoPopup.kt` and completing the implementation referenced in a TODO comment to improve maintainability and code clarity. |
| Technical Debt / Code Convention | PR #177 | Static analysis identified code quality issues including an interface that should be converted to a functional interface and unused imports that should be removed to improve maintainability and code cleanliness. |

## Refactoring Actions for Code Quality Issues

The following refactoring actions were performed to address technical debt and code convention issues identified during code reviews and static analysis.

| PR | Issue Type | Refactoring Technique | Refactoring Description | Impact |
|----|------------|----------------------|-------------------------|--------|
| PR #166 | Technical Debt | **Interface Simplification / Functional Interface Refactoring** | Refactored the `RouteProvider` interface into a functional interface by ensuring it contains a single abstract method. This allows the use of lambda expressions and simplifies implementation. | Improves readability, reduces boilerplate code, and simplifies maintainability. |
| PR #167 | Technical Debt / Code Convention | **Code Cleanup Refactoring** | Removed unused imports, deleted unused private methods, and eliminated commented-out code. Refactored an interface into a functional interface where appropriate. | Reduces clutter, improves readability, and aligns the codebase with clean code standards. |
| PR #169 | Technical Debt | **Remove Unused Parameters & Resolve TODO Refactoring** | Removed unused parameters (`context`, `onDismiss`) from `BuildingInfoPopup.kt` and completed the implementation referenced in a TODO comment. | Simplifies method signatures, reduces confusion, and improves maintainability. |
| PR #177 | Technical Debt / Code Convention | **Static Analysis Refactoring** | Converted an interface to a functional interface and removed unused imports as recommended by static analysis tools. | Improves code clarity, enforces coding standards, and reduces technical debt. |


---

## Sprint 4 Quality Measurements

The main goal of Sprint 4 was to continue implementing core application features using the updated project architecture introduced in the previous sprint. 

Quality data was collected using:
- GitHub Actions (CI)
- SonarQube / SonarCloud static analysis

| Metric | Sprint 4 Observation |
|------|----------------------|
| Size(LOC) | 12434 |
| Duplication | 0.0 % |
| Documentation | 8.2% |
| Complexity | 425 |
| Technical Debt | 4h 41m |
| Security Vulnerabilities | 0 |
| Code Convention Violations | 28 |

CI and static analysis results are available here:
https://github.com/das-bhaskar/Conco-ordinates/actions

## Pull Requests Addressing Issues (Sprint 4)

The following pull requests addressed code quality issues identified during code reviews.

| Issue Type | PR | Description |
|------------|-------------|-------------|
|  Code Convention Violations | PR #282 | Static analysis identified naming convention issues (local variable not matching required naming pattern) and unused imports that should be removed to improve code readability and maintain coding standards. |
| Technical Debt | PR #282 | Several maintainability issues were detected including unused function parameters, variables assigned but never used, and incomplete or inefficient implementations that should be cleaned up to reduce technical debt. |
| Complexity / Maintainability | PR #282 | Functions with excessive parameters and high cognitive complexity were detected, indicating a need for refactoring to simplify logic and improve maintainability. |
| Code Complexity / Technical Debt | PR #276 | Static analysis detected a method with cognitive complexity of 28, exceeding the allowed threshold of 15, indicating the need for refactoring to simplify the logic and improve maintainability. |
| Technical Debt / Code Smells | PR #267 | Static analysis identified multiple maintainability issues, including function calls that should be replaced with indexed accessors, a method exceeding cognitive complexity limits, and unnecessary null-safe access operators, all of which increase technical debt and reduce code clarity. |
| Technical Debt / Code Smells | PR #181 | Static analysis identified multiple maintainability and design issues, including hardcoded dispatchers, unused function parameters, high cognitive complexity, unused assigned values, excessive function parameters, and chained `if` statements that could be simplified. These issues increase technical debt and reduce code clarity and maintainability. |


## Refactoring Actions and Code Quality Improvements

The following refactoring actions were performed to address technical debt, reduce complexity, improve performance, and resolve issues detected by SonarQube static analysis.

| Refactoring Area | Link to Refactoring  | Issue Identified | Action Taken | Impact on Code Quality |
|------------------|------------------|------------------|--------------|------------------------|
| Architecture | [Link to MapScreen.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-6674844ac56c1045097998b93b450725744975ef25739b5b09f43d13a8c37dbeR58) | `MapsActivity.kt` was becoming a "God Object" handling UI logic, navigation state, and dependency management | Extracted UI logic into `ui/screens` package (`MapScreen.kt`, `CalendarScreen.kt`) and introduced Jetpack Navigation | Reduced cognitive complexity and improved maintainability by applying the **Single Responsibility Principle** |
| Performance Optimization | [Link to WeekCalendarView.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-0395606c896f68eb25ea0eac45d7ee6041ce3ae8a74070979431f21edb6eba49R135-R142) | Inefficient building lookup using `.flatMap` and `.firstOrNull` causing repeated iteration | Introduced indexed lookup using `Map<String, Building>` in `MapViewModel` | Reduced lookup complexity from **O(n)** to **O(1)** and improved runtime performance |
| State Management | [Link to CalendarScreen.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-6343d516ea321fa5f992c1e3af224e6aa780af92d29c19a83669cbb9271ccf71R58-R64) | Unused or inconsistent state variables in `WeekCalendarView.kt` flagged by SonarQube | Fixed state handling for `pendingEvent` and ensured it clears on Confirm, Cancel, and Dismiss actions | Eliminated potential UI race conditions and prevented stale UI states |
| Security / Testability | [Link to ShuttleRouteProvider.kt‎](https://github.com/das-bhaskar/Conco-ordinates/pull/267/changes#diff-c9c9cba8872a04613be2fb8a61c21bc438b32e1dbbae69fb8cbb5dc791705850R28-R30) | `CalendarProvider` instantiated `OkHttpClient` internally, preventing safe network testing | Introduced **Dependency Injection** for `OkHttpClient` and API configuration | Enabled proper unit testing using mock servers and improved security test coverage |
| Reliability |  [Link to ShuttleRouteProvider.kt‎](https://github.com/das-bhaskar/Conco-ordinates/pull/267/changes#diff-c9c9cba8872a04613be2fb8a61c21bc438b32e1dbbae69fb8cbb5dc791705850R34-R43) | Error handling removed from route calculation logic during earlier refactor | Restored `try-catch` handling in `calculateRouteWithState` | Prevents crashes from API failures and improves application stability |
| Code Convention | [Link to MapViewModel.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-a7ea262de112226e3caa871f834af2a17189402e78faa4195cdbda58795bde7bR327-R328) | Minor Kotlin formatting and naming inconsistencies | Applied code formatting and naming standard corrections | Improved readability and compliance with Kotlin coding standards |

---