# Sprint 6 (March 23 – April 5)

## Sprint Goal

Complete the remaining Epic 4 indoor navigation user stories carried over from Sprint 5, deliver Epic 5 outdoor Points of Interest discovery and directions, and achieve full end-to-end and unit test coverage for both epics.

---

## Scope

- Completion of Epic 4 user stories pushed from Sprint 5 (US-4.4, US-4.5, US-4.6).
- Full implementation of Epic 5 outdoor POI discovery and directions (US-5.1, US-5.2).
- End-to-end testing for Epic 4 and unit testing for Epic 5.
- Code coverage metric verification via SonarQube.
- Building information panel additions and UI polish.

---

## Sprint 6 Summary

Sprint 6 was the most feature-complete sprint of the project, delivering the remainder of Epic 4 and the entirety of Epic 5 within a single sprint window. The three Epic 4 user stories carried over from Sprint 5 — POI highlighting on indoor maps (US-4.4), multi-floor navigation (US-4.5), and full indoor→outdoor→indoor inter-campus navigation (US-4.6) — were all completed and merged via PR #388, which represented the largest single PR in the project's history at over 30,000 raw line additions.

Epic 5 outdoor Points of Interest was delivered in parallel. US-5.1 introduced a full POI discovery pipeline backed by the Google Places Nearby Search REST API, including category filtering, map marker rendering, and a nearest-POI search and filter layer. US-5.2 extended this by connecting outdoor POIs to the existing routing flow, allowing users to request directions to any discovered POI directly from the map. The Epic 5 implementation was initially developed in PR #390 and finalised in PR #398 due to merge conflicts.

The sprint also included a tunnel and bridge connector feature (US-4.7, tasks #360–#363), which added underground and above-ground building connector data to the indoor routing graph, enabling seamless navigation between physically connected buildings such as the Hall and MB buildings without requiring users to exit outdoors. Building information panels were added to the map popup (PR #421), and supplementary unit tests were merged to improve overall coverage (PR #384).

The sprint closed with end-to-end Maestro testing for Epic 4 and unit testing for Epic 5, alongside SonarCloud quality gate verification confirming 0 new issues, 0 security vulnerabilities, and 0.0% duplication on all new code.

---

## Challenges Faced During Sprint 6

### 1. Scale of Indoor Navigation Implementation
The complete Epic 4 implementation required coordinating over 54 changed files across data, logic, and UI layers simultaneously. Maintaining architectural consistency — particularly enforcing `IIndoorRepository` throughout the logic layer and keeping composables stateless — demanded multiple review-and-fix cycles before the PR was ready to merge.

### 2. Coverage Regression from New Code Volume
The sheer volume of new indoor and POI code caused overall test coverage to drop from approximately 88% to 74.25% immediately after the initial Epic 4 merge. The team had to conduct a dedicated test-writing pass to recover coverage to 82.23% before the sprint could close cleanly against the SonarCloud quality gate.

### 3. POI Merge Conflicts
The Epic 5 POI implementation (PR #390) accumulated merge conflicts after Epic 4 landed on main mid-sprint. The PR had to be closed and its commits squashed into a fresh PR (#398) to achieve a clean merge, adding coordination overhead near the end of the sprint.

### 4. Tunnel Connector Data Accuracy
Adding tunnel and bridge connector data for US-4.7 required verifying the physical connectivity of all Concordia buildings against architectural records. One data error — the EV building's tunnel connection being incorrectly marked as false — was caught during code review and corrected before merge.

---

## Sprint 6 User Stories

| User Story ID | Description | Story Points | Status |
|---------------|-------------|-------------|--------|
| US-4.4 | Highlight Indoor Points of Interest | 3 | Completed |
| US-4.5 | Navigation Between Floors | 3 | Completed |
| US-4.6 | Inter-Campus Navigation (indoor navigation) | 4 | Completed |
| US-5.1 | Locate outdoor point of interest | 4 | Completed |
| US-5.2 | Directions to Outdoor POIs | 3 | Completed |
| **Total Planned** | | 17 | |
| **Completed** | | 17 | |

Project velocity after Sprint 6: 17

(17 story points were completed during this sprint.)

---

## Sprint 6 Burndown Chart

![Burn_Down_Sprint_6_Including_Remaining_Issues png](https://github.com/user-attachments/assets/5b3d2e6d-4fdd-4234-a853-ea95a3e2c5b4)

The burndown chart for Sprint 6 shows a pattern that is the inverse of ideal: the actual line remains nearly flat at the full scope of approximately 103 tasks from Day 0 through Day 9, before dropping steeply in the final three days of the sprint.

This shape reflects the nature of the work delivered during Sprint 6. The two primary deliverables — the complete Epic 4 indoor navigation implementation (PR #388) and the Epic 5 outdoor POI feature (PR #390 / #398) — were large, architecturally complex features that required sustained development effort before any individual task could be marked closed. Because the tasks within each epic were tightly interdependent (for example, cross-floor routing depended on the pathfinder, which depended on the building config, which depended on the repository interface), the majority of the sprint's 32 issues could only be closed once the corresponding PR was reviewed, revised, and merged rather than incrementally throughout the sprint.

The steep drop between Day 11 and Day 13 corresponds directly to the merge of PR #388 and PR #398, which together closed the bulk of the Epic 4 and Epic 5 task issues in rapid succession. The final bar at Day 13 reflects the last round of closures covering testing issues (#392, #393) and the SonarCloud coverage metric verification (#182).

While this back-loaded delivery pattern diverges from the ideal steady burndown, all 32 Sprint 6 issues were closed by the end of the sprint window. The chart illustrates a common characteristic of large feature sprints where integration-dependent tasks cannot be closed until the full implementation clears code review, rather than reflecting incomplete work or scope creep.

---

## Implementation Overview

- All features were implemented through Pull Requests.
- Each PR included a clear description and referenced the associated issue.
- At least one team member reviewed each PR before merging.
- End-to-end tests were written using Maestro and unit tests were added as a dedicated PR.
- CI and SonarCloud quality gate checks were required prior to merge approval.

This ensured controlled feature integration and code quality validation throughout the sprint.

---

## Sprint 6 Outcome

Sprint 6 delivered the complete Epic 4 and Epic 5 feature sets, bringing the project to full functional parity with the original product vision. Users can now navigate indoors across all mapped floors of the Hall, CC, and MB buildings, request routes that seamlessly transition between indoor walking, outdoor walking, and indoor arrival, discover nearby outdoor POIs by category, and request directions to any POI directly from the map.

The sprint closed with all 32 Sprint 6 issues in a closed state, SonarCloud reporting a passing quality gate with 0 new issues and 0 security hotspots, and end-to-end Maestro test coverage confirming the full Epic 4 journey flow on device. All technical debt items deferred from earlier sprints within Epic 4 — including the tunnel connector data and building information panel — were resolved within this sprint window.