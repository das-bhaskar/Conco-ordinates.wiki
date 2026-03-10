# Sprint 4 (Feb 23 – Mar 8)


## Sprint Goal

The main goal of Sprint 4 was to continue implementing core application features using the updated project architecture introduced in the previous sprint. The team aimed to stabilize the new **Jetpack Compose UI framework**, implement the remaining navigation-related features, and improve overall code quality. Another key objective of the sprint was to strengthen the project’s development practices by introducing appropriate **design patterns**, expanding **automated testing**, and addressing technical debt identified through code quality analysis tools.

---

## Scope

- Implementing planned application features using the new **Jetpack Compose-based UI architecture**.
- Following development best practices including **Pull Requests, peer code reviews, and unit testing** for all implemented features.
- Introducing and integrating **design patterns** within the project to improve code organization and maintainability.
- Addressing **technical debt and security warnings** reported by **SonarQube** in order to improve overall code quality.
- Expanding the **automated system/UI testing framework** to ensure newly implemented features are properly tested.
- Creating **UI mockups for the user stories planned for Release 3 (Sprints 5 and 6)** and gathering feedback from the product owner.
- Preparing the infrastructure for **usability testing**, including recruiting potential participants and running a pilot usability test.
- Conducting the **Sprint 4 retrospective** and collecting feedback from the product owner through acceptance testing.
- Planning the next sprint by organizing upcoming user stories in **GitHub Projects**.

---

## Sprint 4 Summary

Sprint 4 focused on continuing the development of the core application features while improving the overall code quality, testing coverage, and architectural structure of the project. Following the major UI refactoring performed in Sprint 3, the team continued implementing features using the new **Jetpack Compose-based architecture**, which simplified UI development and improved maintainability.

During this sprint, the team followed the same development practices established in previous sprints, including submitting feature implementations through **Pull Requests**, conducting **peer code reviews**, and writing **unit tests** for the newly implemented components. These practices helped maintain code quality and allowed team members to provide feedback and suggest improvements during development.

An important focus of Sprint 4 was the introduction of **design patterns** within the project to improve the overall architecture. The team investigated suitable design patterns and began integrating them into the codebase. These implementations were documented through commits and pull requests that show how the design patterns evolved, including the addition of abstract methods and new subclasses where necessary.

The team also worked on improving the **code quality of the project** by addressing technical debt and resolving security warnings identified by **SonarQube**. In preparation for the next release, the team created **UI mockups for the user stories planned for Release 3**. These mockups were reviewed with the product owner to gather feedback and ensure that the upcoming features align with user needs and expectations.

Testing was another important component of this sprint. The team expanded the automated testing infrastructure by adding **UI tests** for the newly implemented features using Espresso. Additionally, the team began preparing for usability testing by **recruiting potential users and conducting a pilot usability test**. This pilot test helped verify that the testing setup and tools function correctly before conducting full usability testing in the next release.

---


### Challenges Faced During Sprint 4

During Sprint 4, the team encountered several challenges while continuing development after the major architectural changes introduced in the previous sprint.

### 1. Stabilizing the New UI Architecture
After migrating the project to **Jetpack Compose**, the team needed additional time to stabilize the new UI implementation and adapt existing components to the new framework. Although Compose simplifies UI development, it required the team to adjust to a different development approach compared to the traditional XML-based layouts.

### 2. Integrating Design Patterns into an Existing Codebase
Introducing design patterns into the existing architecture required careful planning to avoid unnecessary complexity. Some components had to be refactored to properly implement these patterns, which required additional development time.

### 3. Expanding Automated Testing
Adding automated **UI tests** for new features required setting up additional testing infrastructure and ensuring that the tests worked reliably with the updated UI framework.

### 4. Preparing for Usability Testing
Recruiting users and organizing the infrastructure for usability testing required coordination among team members. Conducting a pilot usability test also required preparation to ensure the tools and testing environment were functioning properly.

Despite these challenges, the sprint successfully improved the **architecture, testing capabilities, and code quality** of the project, while continuing progress toward the implementation of the core application features.

### 5. SonarQube Code coverage
While trying to implement code coverage into our SonarQube report, we realized that the current version of AGP that we are using, AGP 9.0.0, is not compatible with the curent version of the SonarQube Gradle plugin 6.0.1.5171. Indeed, AGP 9.0.0 removed the legacy AppExtension API that the plugin relies on. Therefore we had to settle for a CLI scanner approach, which caused us issues during its implementation. The CLI scanner requires you to manually specify source directories, test directories, compiled class paths, and coverage report paths, it has no awarness of our build, making it more tedious to implement compared to the plugin. 


---


### Sprint 4 User Stories

| User Story ID | Description | Story Points | Status |
|---------------|-------------|-------------|--------|
| US-2.3 | Show outdoor directions on the map | 5 | Completed |
| US-2.4 | Inter-Campus Navigation | 3 | Completed |
| US-2.5 | Support multiple transportation methods | 7 | Complete |
| US-2.6 | Support Concordia Shuttle Service | 3 | Complete |
| US-2.7 | Determine Concordia Shuttle Availability | 3 | Completed |
| US-2.8 | Determine nearest shuttle stop | 4 | Completed |
| US-3.1 | Connect to Google Calendar | 5 | Completed |
| US-3.2 | Multiple Calendar Support | 4 | Completed |
| US-3.3 | Find classroom from next calendar event | 3 | Completed |
| US-3.4 | Generate Directions to Next Class | 7 | Completed |
| **Total Planned** |  | **44** |  |
| **Completed** |  | **44** |  |


---

### Project Velocity after Sprint 4

Project velocity after Sprint 4: **44**

(Several user stories that were pushed from Sprint 3 were completed in this sprint after the UI migration to Jetpack Compose was finalized.)

## Sprint 4 Burndown Chart
<img width="779" height="614" alt="image" src="https://github.com/user-attachments/assets/61cb4bc0-1823-4f39-b24e-8ff3e5c82f3f" />


---

### Sprint 4 Outcome

Sprint 4 stabilized the Jetpack Compose architecture while continuing the implementation of core navigation features. The sprint also improved code quality, testing infrastructure, and project readiness for upcoming usability testing.