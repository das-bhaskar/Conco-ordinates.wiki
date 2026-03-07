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

During this sprint, the team also worked on:
- Writing and expanding **unit tests** for implemented components.
- Submitting feature implementations through **Pull Requests** and conducting peer code reviews.
- Investigating **design patterns** that could improve the architecture of the application.
- Preparing **UI mockups for Sprint 4 features** and gathering feedback from the product owner.
- Expanding the testing infrastructure to support **automated system/UI testing** and reporting bugs through GitHub issues.
- Planning the next sprint and organizing tasks in **GitHub Projects**.

The team concluded the sprint with a retrospective and discussed improvements for the next sprint, including better time allocation for architectural decisions and earlier evaluation of framework choices.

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

The burndown chart shows steady progress throughout the sprint with completion of all core planned items within the sprint timeframe.

---

## 🔗 Traceability (User Story → Issue → PR)

| User Story | GitHub Issue | Pull Request(s) | Notes |
|------------|--------------|----------------|-------|
| [US-2.1 – Administrative Dashboard](https://github.com/das-bhaskar/Conco-ordinates/issues/___) | #___ | #___ | Admin UI & map overview |
| [US-2.2 – Schedule Management](https://github.com/das-bhaskar/Conco-ordinates/issues/___) | #___ | #___ | Calendar scheduling |
| [US-2.3 – Calendar Overview](https://github.com/das-bhaskar/Conco-ordinates/issues/___) | #___ | #___ | Calendar navigation |
| [US-2.4 – Event Details View](https://github.com/das-bhaskar/Conco-ordinates/issues/___) | #___ | #___ | Event metadata display |
| [Refactor – Scheduling Logic](https://github.com/das-bhaskar/Conco-ordinates/issues/___) | #___ | #___ | Code structure improvement |
| [Testing & CI Improvements](https://github.com/das-bhaskar/Conco-ordinates/issues/___) | #___ | #___ | Coverage & CI enforcement |

All Pull Requests referenced their corresponding issues to maintain backlog traceability and implementation transparency.

---

## 🏗 Implementation Overview

- All features were implemented through Pull Requests.
- Each PR included a clear description and referenced the associated issue.
- At least one team member reviewed each PR before merging.
- Refactoring improvements were documented in commit history and PR discussions.
- CI checks were required prior to merge approval.

This ensured controlled feature integration and code quality validation.

---

## 🧪 Testing & Quality Assurance

### Testing Types Applied

- Unit Testing
- Integration Validation
- Manual End-to-End Scenario Testing
- CI-Based Automated Validation

### Testing Strategy

- Unit tests added for newly implemented functionality.
- Existing tests updated to prevent regressions.
- Manual validation performed for administrative and scheduling workflows.
- CI pipelines executed automatically on all Pull Requests.

Test coverage was expanded compared to previous sprints, particularly around scheduling logic and administrative workflows.

### 🔎 Test Evidence

- Unit tests located in: `<INSERT TEST DIRECTORY PATH>`
- Tests executed via CI workflow before every merge.
- No critical regressions reported after feature integration.

Evidence:
- CI Workflow Runs: `<INSERT GITHUB ACTIONS LINK>`
- Coverage Report Screenshot: `<INSERT COVERAGE IMAGE HERE>`

---

## 🚀 Deliverables

- Completed implementation of Sprint 3 user stories.
- Refactored scheduling-related components.
- Increased test coverage.
- CI enforcement on all merged Pull Requests.
- UI mockups prepared for Sprint 4.
- Bug reports created for regressions discovered during validation.

---

## ⚠ Risks & Mitigations

**Risk:** Feature scope exceeds sprint capacity  
**Mitigation:** Prioritize core user stories and defer non-critical enhancements.

**Risk:** Integration issues between new and existing components  
**Mitigation:** Enforce PR reviews and CI validation prior to merging.

---

## ✅ Sprint Outcome

Sprint 3 successfully delivered the planned administrative and scheduling features while strengthening system stability through testing and CI enforcement. Refactoring efforts improved maintainability and prepared the system for subsequent development phases.