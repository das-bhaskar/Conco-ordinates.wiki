# Sprint 2 (Jan 26 – Feb 8)


## Sprint Goal

Deliver the core campus navigation features defined in the Sprint 2 backlog and transition the project from planning into stable feature implementation with structured testing and review processes.

---

## Scope

Sprint 2 focused on implementing foundational campus map functionality:

- US-1.1: View SGW campus map  
- US-1.2: View Loyola campus map  
- US-1.3: Model the shapes for campus buildings  
- US-1.4: Toggle button to switch between campuses  
- US-1.5: Show the current building  
- US-1.6: Display building information (pushed to Sprint 3)

Most planned features were implemented, reviewed, and merged. One story was pushed due to underestimation of integration complexity.

---

## Implementation Overview

- Core map functionality implemented via Pull Requests.
- Each PR referenced its associated GitHub issue.
- Peer reviews conducted before merging.
- SonarQube used to identify maintainability issues.
- CI pipeline enforced before merge approval.

Sprint 2 marked the team's first full delivery cycle and established structured development practices.

---

## Testing & Quality Assurance

### Testing Types Applied

- Unit Testing  
- Manual End-to-End Scenario Testing  
- Static Code Analysis (SonarQube)  
- CI-Based Automated Validation  

### Testing Strategy

- Unit tests written for implemented map and UI behaviors.
- Manual walkthroughs performed for complete user workflows.
- Feature demonstrations recorded to validate integration behavior.
- SonarQube used to detect code smells and maintainability risks.
- CI checks required successful execution before merging.


## 📊 Sprint 2 User Stories

| Story ID | User Story | Story Points | Status |
|----------|------------|--------------|--------|
| US-1.1 | View SGW campus map | 5 | Completed |
| US-1.2 | View Loyola campus map | 5 | Completed |
| US-1.3 | Model campus building shapes | 3 | Completed |
| US-1.4 | Toggle between campuses | 3 | Completed |
| US-1.5 | Show current building | 5 | Completed |
| US-1.6 | Display building information | 8 | Pushed to Sprint 3 |
| **Total Planned** |  | **29** |  |
| **Completed** |  | **21** |  |

---

## 🚀 Sprint 2 Velocity

**Total Completed Story Points: 21**

US-1.6 (8 points) was reprioritized to Sprint 3 due to integration complexity.

---

## 📉 Sprint 2 Burndown Chart

<img width="767" height="614" alt="Sprint 2 Burndown" src="https://github.com/user-attachments/assets/ff5010cc-d65f-472e-815c-d4bb89b3a79f" />

<img width="767" height="614" alt="Sprint 2 Burndown Alternative" src="https://github.com/user-attachments/assets/e02a196e-2828-471e-9086-c774ccef29e8" />

The burndown chart reflects steady progress with a late sprint adjustment due to story reprioritization.

---



## Challenges Faced & Lessons Learned

### Underestimation of Feature Complexity
One story required more integration effort than expected and was deferred to maintain code quality.

### Time Coordination
Balancing feature development, testing, and static analysis required improved sprint pacing.

### E2E Automation
Full automated E2E testing was not implemented; validation was conducted manually. Automation is planned for future sprints.

---

## 📌 Stories Pushed to Sprint 3

- **US-1.6 – Display Building Information**

---

## 🔧 Process Improvements

- Stronger board discipline compared to Sprint 1.
- Better PR review discussions.
- Integration of SonarQube improved code maintainability awareness.
- More realistic velocity baseline established.

---

## ✅ Sprint Outcome

Sprint 2 successfully delivered the core campus navigation features and transitioned the team into structured development practices. While one story was deferred, the sprint strengthened estimation accuracy, code review discipline, and testing awareness, laying a stable foundation for Sprint 3.