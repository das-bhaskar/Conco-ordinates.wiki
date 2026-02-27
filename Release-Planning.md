printf "> ⚠️ This page has been reorganized.\n>\n> Please start here: [[Release 1 Overview]]\n>\n> Related pages:\n> - [[Release 2 Overview]]\n> - [[Release 3 Overview]]\n\n---\n\n" | cat - Release-Planning.md > temp && mv temp Release-Planning.md

# Sprint 1 Summary (Jan 12 – Jan 25)

## Overview

Sprint 1 focused on establishing the foundation of the project rather than implementing core application features. The primary objective was to prepare the repository, documentation, backlog, and design artifacts to ensure a structured and efficient development process in future sprints.

During this sprint, we:

- Initialized the project repository and established continuous integration using GitHub workflows to support automated builds and checks.
- Structured the project Wiki following the required documentation framework to ensure consistency and clarity.
- Developed the complete product backlog in GitHub Projects by translating all functional requirements into structured user stories with clearly defined acceptance criteria.
- Organized user stories under their respective EPICs and applied consistent labeling to maintain traceability across the project.
- Identified key user personas and incorporated accessibility perspectives to ensure inclusivity in the system design.
- Produced preliminary UI mockups for features targeted in Sprint 2 and prepared them for product owner review.
- Drafted foundational design models, including a high-level domain model and a component diagram to guide architectural decisions.
- Selected and prioritized a subset of backlog items for Sprint 2 based on feasibility and scope.
- Held a Sprint 1 retrospective session and got feedback from the product owner.

## Challenges

The main challenge during Sprint 1 was coordination and organization within a relatively large team. Establishing clear communication channels and aligning everyone on responsibilities required additional effort, especially during the initial setup phase.

Following up on deadlines proved difficult, as task ownership and expectations needed to be clarified early on. Additionally, some team members joined later in the sprint, which required onboarding efforts and redistributing certain tasks to maintain progress.

To address these challenges, we:
- Clarified roles and responsibilities within the team.
- Established more structured communication and regular check-ins.
- Broke down larger tasks into smaller, manageable items.
- Ensured late-joining members were briefed on project goals, backlog structure, and current progress.

These adjustments helped improve coordination and better prepare the team for Sprint 2.


## Outcome

By the end of Sprint 1, the project had:
- A structured and prioritized backlog.
- Clearly defined EPICs and user stories.
- Initial UI and system design artifacts.
- A concrete implementation plan for Sprint 2.

Sprint 1 successfully established a strong planning and design foundation for the development phase.


---


## Sprint 1 Burndown Chart

<img width="767" height="614" alt="image" src="https://github.com/user-attachments/assets/a40562f6-a67f-4b0e-bd0e-8fc823cef0ac" />

<img width="767" height="614" alt="image" src="https://github.com/user-attachments/assets/07c646a8-f725-43d8-bb2a-f9e74132f713" />


---


# Sprint 1 Retrospective

Sprint 1 focused on laying the foundation of the project: organizing the repository, defining the backlog, designing initial artifacts, and aligning the team. As this was our first sprint working as a large group, much of the challenge revolved around coordination, communication, and decision-making.



## What Went Well

- **Team Communication & Collaboration**  
  Several members highlighted strong communication, good meeting planning, and overall team chemistry. Most team members were responsive and showed initiative.

- **Organizational Setup**  
  The GitHub repository, documentation structure, and backlog organization were successfully established. Planning documents and wiki organization were completed.

- **Positive Work Environment**  
  Meetings were generally friendly and collaborative, creating a comfortable space for discussion and idea-sharing.


## What Didn’t Go Well

- **Deadline Management**  
  Multiple members mentioned delays in completing tasks on time. Some sprint tasks were not finalized within the planned timeframe.

- **API & Technical Decision Delays**  
  Finalizing the tech stack and API decisions took longer than expected, which slowed progress in some areas.

- **Role Adjustments Due to Late Joiners**  
  Team formation changes and accommodating new members mid-sprint required shifting responsibilities and re-aligning tasks.

- **Participation & Accountability Gaps**  
  Not everyone consistently updated tasks or fully participated during work sessions. Some meetings lacked full engagement.

- **Clarity of Task Ownership**  
  In some cases, tasks were not immediately assigned to a specific person, which led to ambiguity in responsibility.


## What We Can Improve

- **Clear Task Assignment**  
  Every task should immediately have a designated owner to improve accountability.

- **Stronger Deadline Discipline**  
  Break larger tasks into smaller subtasks and monitor progress mid-sprint to prevent last-minute rushes.

- **Better Project Board Updates**  
  Ensure GitHub Project tasks are updated consistently so progress is transparent to everyone.

- **Improve Time Management During Work Sessions**  
  Reduce distractions and maintain focus during scheduled group work time.

- **Encourage Full Participation**  
  Make sure everyone has a defined role and something concrete to work on each sprint.

- **Faster Technical Decision-Making**  
  Set decision deadlines for tech stack and API discussions to avoid blocking progress.


## Action Plan for Sprint 2

- Continue daily scrums (standing up to keep them concise).
- Assign clear ownership to every backlog item.
- Introduce a mid-sprint checkpoint to monitor progress.
- Enforce consistent task board updates.
- Improve accountability and reduce micromanagement by balancing autonomy with responsibility.


## Overall Reflection

Sprint 1 was primarily organizational, and the biggest challenge was coordinating a large team while managing deadlines and onboarding new members. Despite these challenges, we successfully established a structured foundation for the project.

The retrospective helped us identify concrete improvements in communication, accountability, and time management. With clearer ownership and better deadline tracking, Sprint 2 is expected to be more execution-focused and efficient.

---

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

# Sprint 2 Retrospective

Sprint 2 focused on implementing core features of the application and preparing Release 1. Compared to Sprint 1, this sprint was more execution-oriented and required stronger coordination, technical decision-making, and time management.


## What Went Well

- **Feature Implementation**
  The planned features were successfully implemented, and most user stories were completed within the sprint. Development progressed efficiently once the technical setup was stable.

- **Wiki Documentation**
  The wiki was well documented, and project documentation was maintained clearly throughout the sprint.

- **Presentation Preparation**
  Slides were completed as planned and prepared for the release presentation.

- **Team Collaboration**
  Despite some challenges, the team collaborated effectively and delivered the majority of planned work.


## What Didn’t Go Well

- **Initial Setup Challenges**
  Some team members experienced delays setting up Android Studio and configuring the development environment, which slowed early sprint progress.

- **SonarQube Configuration Issues**
  Setting up and running SonarQube introduced unexpected complications that required additional troubleshooting time.

- **Time Management & Deadline Pressure**
  Some tasks and documentation were completed close to the deadline, causing unnecessary pressure near the end of the sprint.

- **Sprint Completion Timing**
  The team was slightly behind schedule on certain items because after the feedback from the PO for Sprint 1 a lot of things needed to be re-done, resulting in last-minute effort to finalize deliverables.


## What We Can Improve

- **Better Early Sprint Planning**
  Tasks should be broken down more clearly at the beginning of the sprint to avoid rushing toward the end.

- **Earlier Completion of Core Tasks**
  Aim to complete major implementation work before the final days of the sprint to leave buffer time for testing and refinement.

- **Environment Setup Support**
  Create a short setup guide or onboarding checklist to prevent delays when configuring development tools.

- **Stronger Mid-Sprint Checkpoints**
  Introduce a progress review halfway through the sprint to identify risks early.


## Action Items for Sprint 3

- Finalize remaining pushed user story early in the sprint.
- Improve estimation accuracy for technical tasks.
- Allocate dedicated time for testing and quality assurance before deadlines.
- Maintain consistent task board updates to track progress transparently.


## Overall Reflection

Sprint 2 marked the team’s transition into active feature development. While most planned features were successfully delivered, the sprint highlighted areas for improvement in time management, technical setup preparation, and quality assurance processes.

The team demonstrated growth compared to Sprint 1, especially in implementation and documentation. With better pacing and earlier risk detection, Sprint 3 is expected to run more smoothly and efficiently.
---

# Sprint 3 (Feb 9 – Feb 22)

### Objectives
- Implement the planned user stories selected for Sprint 3.
- Improve code quality through systematic refactoring based on PR feedback.
- Increase test coverage and stabilize existing features.
- Prepare UI mockups for the user stories planned in Sprint 4.

### Scope
- Core feature implementation as defined in the Sprint 3 backlog.
- Minor improvements and refinements to existing features based on user and product owner feedback.
- Technical debt reduction through refactoring.

### Planned User Stories

| Story ID | User Story | Story Points | Status |
|----------|------------|--------------|--------|
| US-1.1 | |  |  |
| US-1.2 | |  |  |
| US-1.3 |  | |  |
| US-1.4 | |  | |
| US-1.5 |  | |  |
| US-1.6 |  |  |  |
| Total |  |  |  |

## Sprint 3 Burndown Chart

<img width="1688" height="1351" alt="Burn Down Sprint 3" src="https://github.com/user-attachments/assets/837f4e1c-c31c-4f9b-a0d4-f8cf739af847" />

---

### Implementation
- All features implemented via Pull Requests.
- Each Pull Request includes:
  - Clear description of the change
  - Reference to the user story or issue it addresses
  - Assignment of at least one reviewer
- Refactoring efforts documented through commit messages and PR discussions.

### Testing Strategy
- Unit tests written for newly implemented functionalities.
- Existing tests updated where necessary to prevent regressions.
- CI pipelines executed on all Pull Requests.
- Manual system testing performed for features under development.

### Deliverables
- Completed implementation of Sprint 3 user stories.
- Updated and extended test suite.
- Refactoring commits and PRs documented.
- UI mockups prepared for Sprint 4 user stories.
- Bug reports created for any regressions identified during testing.

### Risks and Mitigations
- **Risk:** Feature scope exceeds sprint capacity  
  **Mitigation:** Prioritize core user stories and defer non-critical enhancements.  
- **Risk:** Integration issues between new and existing components  
  **Mitigation:** Enforce PR reviews and CI testing before merging.

## Sprint 3 Retrospective

## Sprint Retrospective Summary

### ✅ What Went Well
- Improved team communication through more frequent meetings.
- Refactoring improved code readability and maintainability.
- Previously blocked tasks were successfully resolved.
- Better coordination between frontend and backend development.
- Code reviews helped improve overall code quality.

### 🔧 What We Will Improve
- Start tasks earlier in the sprint to avoid last-minute pressure.
- Improve communication of progress and blockers.
- Make meetings more concise and focused.
- Break down tasks more clearly at the start of the sprint.
- Avoid large pull requests to simplify reviews.

### 📌 Action Items for Next Sprint
- Post daily progress updates in the team channel (done, next, blockers).
- Break large tasks into smaller, clearly defined tickets.
- Split large pull requests into smaller, focused PRs.
- Define clear deadlines and task owners during sprint planning.
- Keep stand-up meetings short and focused (10–15 minutes).
- Begin implementation earlier in the sprint timeline.

https://easyretro.io/publicboard/FWfuNkWtbwh6m2bNOal8PdgPmJG3/ba911561-fbc3-4793-82aa-9e18975139b2