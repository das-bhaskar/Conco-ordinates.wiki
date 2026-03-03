# Sprint 2 Summary (Jan 26 – Feb 8)

## Overview

Sprint 2 focused on implementing core application features and transitioning from planning/design to actual development. The primary goal was to deliver selected user stories from the backlog, validate functionality, and improve code quality through reviews and testing.

This sprint focused on delivering:

- US-1.1: View SGW campus map
- US-1.2: View Loyola Campus Map
- US-1.3: Model the shapes for campus buildings
- US-1.4: Toggle Button to Switch between both Campuses
- US-1.5: Show the current building
- US-1.6: Show Building Information

Most planned features were successfully implemented and merged through Pull Requests after peer review. One user story was not completed within the sprint timeframe and has been pushed to Sprint 3 due to underestimation of its implementation complexity.


## What Happened During the Sprint

- Core features were implemented and submitted as Pull Requests.
- Code reviews were conducted with active discussion and suggested improvements.
- Unit tests were written for implemented functionality.
- UI mockups for Sprint 3 features were prepared and reviewed with the product owner.
- SonarQube was installed and used to analyze code quality issues.
- End-to-end testing was demonstrated by recording the feature workflows and validating functionality.

This sprint marked the team’s first real development cycle with feature delivery, which provided a clearer picture of our execution capacity.


## Challenges Faced

### 1. Underestimation of Feature Complexity
One user story required more integration work than initially expected. Due to time constraints and to maintain code quality, it was moved to Sprint 3.

### 2. Time Management & Parallel Work
Balancing feature development, testing, code reviews, and SonarQube analysis required better coordination than anticipated.

### 3. E2E Testing Implementation
Instead of implementing automated end-to-end tests, we validated completed features by recording full feature workflows. While this ensured functional validation, full automation of system testing remains an area for improvement in the next sprint.


## Stories Pushed Back

- **[US-1.6 – Show Building Information]**  
  This story was partially completed but required additional refinement and integration work. It has been reprioritized for Sprint 3 to ensure proper completion without compromising quality.


## Stories Brought Forward

No additional major feature stories were brought forward. The team prioritized completing the originally planned Sprint 2 backlog and maintaining stability.


## Process Improvements

- SonarQube helped identify code smells and minor maintainability issues.
- The team became more disciplined in updating the project board compared to Sprint 1.
- Collaboration improved as responsibilities were more clearly distributed.


## Overall Outcome

Sprint 2 successfully transitioned the project from planning to active feature delivery. Most targeted user stories were completed, tested, and reviewed. Although one feature was pushed to Sprint 3, the sprint provided a realistic baseline for estimating team velocity and highlighted areas for improvement in testing automation and task estimation.

Sprint 2 demonstrated stronger coordination, clearer task ownership, and improved technical collaboration compared to Sprint 1.


## Sprint 2 User Stories Table

| Story ID | User Story | Story Points | Status |
|----------|------------|--------------|--------|
| US-1.1 | View SGW campus map | 5 | Completed |
| US-1.2 | View Loyola campus map | 5 | Completed |
| US-1.3 | Model the shapes for campus buildings | 3 | Completed |
| US-1.4 | Add a toggle button to switch between campuses | 3 | Completed |
| US-1.5 | Show the building I am currently located in | 5 | Completed |
| US-1.6 | Display additional building information through pop-up details | 8 | Pushed to Sprint 3 |
| Total |  | 29 | 21 |

---

### Sprint 2 Velocity

**Total Completed Story Points: 21**

The story " Display additional building information through pop-up details" (8 points) was pushed to Sprint 3 and is therefore not included in the velocity calculation.

---

## Sprint 2 Burndown Chart

<img width="767" height="614" alt="image" src="https://github.com/user-attachments/assets/ff5010cc-d65f-472e-815c-d4bb89b3a79f" />

<img width="767" height="614" alt="image" src="https://github.com/user-attachments/assets/e02a196e-2828-471e-9086-c774ccef29e8" />

---

## 🔗 Traceability (Backlog → Issues → PRs)

Sprint 2 focused on user stories US-1.1 through US-1.6 and backend integration. The following table links each story to its implementation evidence.

| User Story | GitHub Issue | Pull Request(s) | Status | Notes |
|-------------|--------------|----------------|--------|--------|
| US-1.1 | https://github.com/das-bhaskar/Conco-ordinates/issues/___ | https://github.com/das-bhaskar/Conco-ordinates/pull/___ | Completed | Campus switching |
| US-1.2 | https://github.com/das-bhaskar/Conco-ordinates/issues/___ | https://github.com/das-bhaskar/Conco-ordinates/pull/___ | Completed | Marker selection |
| US-1.3 | https://github.com/das-bhaskar/Conco-ordinates/issues/___ | https://github.com/das-bhaskar/Conco-ordinates/pull/___ | Completed | Location search |
| US-1.4 | https://github.com/das-bhaskar/Conco-ordinates/issues/___ | https://github.com/das-bhaskar/Conco-ordinates/pull/___ | Completed | Marker visualization |
| US-1.5 | https://github.com/das-bhaskar/Conco-ordinates/issues/___ | https://github.com/das-bhaskar/Conco-ordinates/pull/___ | Completed | Search results list |
| US-1.6 | https://github.com/das-bhaskar/Conco-ordinates/issues/___ | https://github.com/das-bhaskar/Conco-ordinates/pull/___ | Partial / Completed | Building information |

Each PR references its related issue, ensuring alignment between backlog planning and delivered implementation.

---

## Action Items for Sprint 3

- Finalize remaining pushed user story early in the sprint.
- Improve estimation accuracy for technical tasks.
- Allocate dedicated time for testing and quality assurance before deadlines.
- Maintain consistent task board updates to track progress transparently.


## Overall Reflection

Sprint 2 marked the team’s transition into active feature development. While most planned features were successfully delivered, the sprint highlighted areas for improvement in time management, technical setup preparation, and quality assurance processes.

The team demonstrated growth compared to Sprint 1, especially in implementation and documentation. With better pacing and earlier risk detection, Sprint 3 is expected to run more smoothly and efficiently.
