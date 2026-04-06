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
| US-4.4 | Highlight Indoor Points of Interest | | Completed |
| US-4.5 | Navigation Between Floors | | Completed |
| US-4.6 | Inter-Campus Navigation (indoor navigation) | | Completed |
| US-5.1 | Locate outdoor point of interest | | Completed |
| US-5.2 | Directions to Outdoor POIs | | Completed |
| **Total Planned** | | | |
| **Completed** | | | |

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