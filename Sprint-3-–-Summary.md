# Sprint 3 (Feb 9 – Feb 22)


## Sprint Goal

Deliver the administrative and scheduling features defined in the Sprint 3 backlog, improve system stability through increased test coverage, and reduce technical debt through structured refactoring.

---

## Scope

- Implementation of Sprint 3 backlog user stories.
- Refinement of previously delivered features based on feedback.
- Targeted refactoring to improve maintainability.
- Increase test coverage by adding unit tests.
- Preparation of UI mockups for Sprint 4.
- Have automated System/UI tests for all implemented features.
- Investigate potential design patterns that could be used in the project.
- Investigate about conducting usability testing.

---

## Sprint 3 Summary

Sprint 3 focused on continuing the implementation of core application features while improving the overall architecture and testing infrastructure of the project. The team initially planned to implement several new features related to navigation, building and floor selection, and user interface improvements.

During development, the team encountered significant challenges with the existing UI implementation that was based on **XML layouts**. The XML-based approach created difficulties in **testing, maintainability, and scalability**, particularly when attempting to implement automated UI tests and extend the application’s interface. In addition, XML layouts are considered part of the **legacy Android UI system**, which made it harder to adopt modern development practices.

After discussing the issue with the team and evaluating alternatives, the decision was made to **refactor the entire UI layer of the application and migrate it to Jetpack Compose**, Android’s modern declarative UI framework. This change required a substantial restructuring of the project and resulted in significant modifications to the existing source code.

Because of this major refactoring effort, many of the planned user stories for this sprint could not be completed within the sprint timeframe and were pushed to the next sprint. However, this architectural change is expected to greatly improve the **maintainability, testing capability, and long-term scalability** of the project.

---


### Challenges Faced During Sprint 3

During Sprint 3, the team encountered several challenges that affected the completion of the originally planned features.

#### 1. Limitations of the XML-based UI Architecture
The project initially used **XML layouts** for building the Android user interface. While this approach works for simple interfaces, it quickly became difficult to maintain as the project grew. UI components were spread across multiple XML files and Kotlin classes, making it harder to track dependencies and implement changes efficiently.

#### 2. Difficulty Implementing Automated UI Testing
One of the goals of Sprint 3 was to expand the automated testing suite for the application. However, the XML-based UI structure created complications when attempting to implement reliable UI tests. The separation between layout files and UI logic increased the complexity of testing individual components and reduced the flexibility of the testing framework.

#### 3. Maintainability and Scalability Concerns
As more features were added, the existing UI architecture made the codebase harder to maintain. Updating the interface often required editing multiple layout files and controller logic, which slowed down development and increased the risk of introducing errors. This raised concerns about the long-term scalability of the project.

#### 4. Major Refactoring to Jetpack Compose
To address these issues, the team decided to migrate the UI layer from XML layouts to **Jetpack Compose**, a modern declarative UI framework for Android. This transition required significant refactoring because the UI components had to be rewritten using Compose’s Kotlin-based structure. As a result, a large portion of the existing source code had to be modified or replaced.

Although this refactoring delayed the implementation of several planned user stories, the decision was made to improve the **long-term maintainability, testing capabilities, and development efficiency** of the project.

#### 5. Impact on Sprint Timeline
Because of the large-scale refactoring effort, many planned features could not be completed within the sprint timeframe and were pushed to the next sprint. However, completing the migration to Jetpack Compose establishes a stronger architectural foundation that will allow faster feature development and improved testing in future sprints.

---

### Sprint 3 User Stories

| User Story ID | Description | Story Points | Status |
|---------------|-------------|-------------|--------|
| US-1.6 | Show Building Information | 8 | Completed |
| US-2.1 | Building Selection for Routing | 5 | Completed |
| US-2.2 | Use current location as start | 3 | Completed |
| US-2.3 | Show outdoor directions on the map | 5 | Pushed to Sprint 4 |
| US-2.4 | Inter-Campus Navigation | 3 | Pushed to Sprint 4 |
| US-2.5 | Support multiple transportation methods | 7 | Pushed to Sprint 4 |
| US-2.6 | Support Concordia Shuttle Service | 3 | Pushed to Sprint 4 |
| US-2.7 | Determine Concordia Shuttle Availability | 3 | Pushed to Sprint 4 |
| US-2.8 | Determine nearest shuttle stop | 4 | Pushed to Sprint 4 |
| **Total Planned** |  | **41** |  |
| **Completed** |  | **16** |  |

---

### Project Velocity after Sprint 3

Project velocity after Sprint 3: **16**

(16 story points were completed during this sprint. Several planned stories were **pushed to Sprint 4** due to the large refactoring effort required to migrate the UI layer from XML layouts to **Jetpack Compose**.)

## Sprint 3 Burndown Chart

<img width="1200" height="800" alt="Burn Down Sprint 3" src="https://github.com/user-attachments/assets/837f4e1c-c31c-4f9b-a0d4-f8cf739af847" />

The burndown chart for Sprint 3 shows a nearly horizontal trend rather than the typical downward slope. This occurred because a significant portion of the sprint was spent on **refactoring the existing codebase** rather than completing new user stories.

During the sprint, the team identified major limitations in the original UI implementation, which was built using **XML-based Android layouts**. The XML approach made the project difficult to maintain, complicated automated testing, and slowed down the implementation of new features. After evaluating these issues, the team decided to migrate the UI layer to **Jetpack Compose**, a modern declarative UI framework for Android.

This migration required **rewriting a large portion of the existing UI code**, since Jetpack Compose uses a completely different structure compared to XML layouts. As a result, much of the team's effort during the sprint was spent restructuring and refactoring the project rather than completing new user stories from the backlog.

Because burndown charts typically track the completion of **user stories or story points**, this refactoring work did not significantly reduce the remaining story points in the sprint backlog. Consequently, the burndown chart appears relatively flat.

Although this impacted the visible progress for the sprint, the refactoring provides several long-term benefits:
- Improved **code maintainability**
- Better **support for automated UI testing**
- A **modern architecture** aligned with current Android development practices
- Faster feature implementation in future sprints

This architectural improvement establishes a stronger foundation for the remainder of the project and will allow the team to complete future user stories more efficiently.

---


## Implementation Overview

- All features were implemented through Pull Requests.
- Each PR included a clear description and referenced the associated issue.
- At least one team member reviewed each PR before merging.
- Refactoring improvements were documented in commit history and PR discussions.
- CI checks were required prior to merge approval.

This ensured controlled feature integration and code quality validation.


---

### Sprint 3 Outcome

Although not all planned user stories were completed during Sprint 3, the sprint resulted in several important outcomes that significantly improved the foundation of the project.

The most significant outcome of this sprint was the **migration of the application's user interface from XML layouts to Jetpack Compose**. This required refactoring a large portion of the existing codebase, but it established a more modern and maintainable architecture for the project. Jetpack Compose simplifies UI development by allowing developers to define UI components directly in Kotlin code, which improves readability, modularity, and maintainability.

This architectural change also improves the project's ability to implement **automated UI testing**, which was difficult to achieve with the previous XML-based UI structure. By adopting Jetpack Compose, the team has created a development environment that better supports modern Android development practices and future feature expansion.

While several user stories were pushed to the next sprint due to the refactoring effort, the work completed during Sprint 3 provides a **stronger architectural foundation** for the remainder of the project. The team expects that future sprints will benefit from improved development speed, better testability, and easier maintenance as a result of the migration to Jetpack Compose.