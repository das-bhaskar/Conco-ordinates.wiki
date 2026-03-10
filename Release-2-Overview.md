## Release 2 Overview (Sprints 3 & 4)

Release 2 marks a **critical transition** in the project. While **Release 1** focused on establishing the project foundation, **Release 2** shifts attention toward **software quality, design maturity, and user-centric validation**.

---

## 1. Architectural Maturity & Design Patterns

During this stage, the focus moves from *“just making it work”* to *“making it right.”*

### Key Objectives
- Implement **formal design patterns** in the application.
- Move beyond basic refactoring (such as Dependency Injection).
- Apply patterns such as:
  - Singleton
  - Observer
  - Factory

### Justification Requirement
Each design pattern must include:
- A description of **where it is implemented in the project**
- A justification explaining **why this pattern solves a specific problem** in the application (e.g., Campus Navigation or Health App).

---

## 2. Rigorous Quality Assurance (The Testing Pivot)

Release 2 emphasizes a **mature testing strategy**.

### Automated Testing
By the end of **Sprint 4**, every implemented feature must include:
- **System tests**
- **UI tests** (e.g., using Espresso or ComposeTestRule)

### Regression Management
If an existing feature breaks:
1. The bug must be **logged as an issue**.
2. The issue must be documented **before fixing the problem**.

This ensures proper **bug tracking and traceability**.

### Static Code Analysis
The team uses **SonarQube** to:
- Detect **technical debt**
- Identify **security vulnerabilities**
- Maintain overall **code quality health**

---

## 3. Transition to User-Centricity

Release 2 introduces **usability testing** to evaluate how real users interact with the app.

### Infrastructure
Tools and processes are prepared to:
- Observe user behavior
- Collect usability feedback

### Pilot Testing
Before the larger usability evaluation planned for **Release 3**, the team conducts a **Pilot Usability Test** to:
- Validate testing procedures
- Identify issues in the usability testing setup
- Improve the evaluation process

---

## 4. Professional Workflow & Traceability

The development process must demonstrate **professional engineering practices**.

### Peer Reviews
Pull Requests should include:
- Active discussion
- Code critiques
- Feedback from team members

### Refactoring Ledger
Whenever code is improved or refactored:
- The change should be **tagged**
- A **reference should be included in the project report**

Example:
- MapViewModel refactor
- Architecture improvements
- Code simplification

---

## Release 2 Milestones Summary

| Focus Area | Primary Goal | Key Deliverable |
|------------|--------------|----------------|
| **Code** | Implementation of Sprint 3 & 4 features | GitHub PRs with code reviews |
| **Design** | Introduction of design patterns | Documented pattern implementations |
| **Quality** | Zero regressions & SonarQube compliance | Updated code quality report |
| **UX** | Preparation for full usability evaluation | Pilot usability test results |
| **Final** | Release 2 presentation | Demonstration of improvements and progress |

---