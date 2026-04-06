# Sprint 5 (March 9 – March 22)

## Sprint Goal

Deliver active outdoor navigation as the core feature of Sprint 5, resolve all outstanding high-priority bugs affecting navigation and calendar functionality, address usability testing issues raised in the last release meeting, and begin early exploratory planning for Epic 4 indoor navigation.

---

## Scope

- Implementation of active turn-by-turn outdoor navigation with live GPS tracking.
- Resolution of all high-priority bugs identified after Sprint 4 integration.
- Addressing usability testing issues raised in the last release meeting.
- Early experimental planning and scoping for Epic 4 (Indoor Navigation).
- Preliminary Sprint 6 backlog refinement based on indoor navigation research.

---

## Sprint 5 Summary

Sprint 5 focused on delivering the active navigation feature set and restoring stability to features introduced in Sprint 4. The primary deliverable was the implementation of outdoor turn-by-turn navigation (Feature Request #299), which replaced the static map view with a dynamic, state-aware navigation experience backed by the Google Directions API. This included real-time route regeneration, polygon-based building arrival detection, dynamic camera bearing control, and a custom `NavigationOverlay` UI component.

In parallel, the team resolved four high-priority bugs that had been reported after the Sprint 4 merge. These bugs affected core user-facing features: ETAs were not updating after being initially retrieved (#308), the "Next Class" pill was not rendering after recent merges (#309), no error message was shown to users on failed Google Calendar authentication (#307), and the active route was displaying only the shuttle bus segment rather than the complete multimodal path (#305). All four were resolved within the sprint.

The team also addressed usability testing issues raised in the last release meeting. Separately, the team conducted exploratory planning for Epic 4 Indoor Navigation — researching A* pathfinding on indoor graphs, floor-plan JSON formats, and cross-floor navigation state machines. No implementation was undertaken; the output of this planning work was a detailed task breakdown that informed the Sprint 6 backlog.

---

## Challenges Faced During Sprint 5

### 1. Complexity of Polygon-Based Arrival Detection
Implementing a reliable "Destination Reached" trigger required moving away from a simple radius check around a building's centre point to a polygon-containment test using the building's actual footprint. Coordinating this correctly within the existing `NavigationEngine` and `MapViewModel` architecture required several review-driven iterations, including fixing a camera bearing snap-to-North bug that occurred during the final approach.

### 2. High-Priority Bug Backlog
Four high-priority bugs surfaced after Sprint 4's integration, all affecting prominently visible features. Addressing them consumed a significant portion of the sprint's available capacity and required careful coordination to avoid introducing regressions into recently stabilised code.

### 3. Indoor Navigation Planning Scope
Early investigation into Epic 4 revealed that indoor navigation is substantially more complex than originally estimated. Requirements around cross-floor pathfinding, accessibility transfer preferences, and the indoor→outdoor→indoor journey state machine were identified during planning. No implementation was started; the planning output was used to construct the detailed Sprint 6 task breakdown that allowed Epic 4 to be delivered in full during the following sprint.

### 4. MVVM Boundary Enforcement During Navigation
The initial implementation of `NavigationOverlay` passed the full `MapViewModel` into the composable, which reviewers correctly identified as an MVVM violation. Resolving this during code review required backtracking on the composable's API design, adding time to the PR cycle for PR #301.

---

## Sprint 5 User Stories

| User Story ID | Description | Story Points | Status |
|---------------|-------------|-------------|--------|
| US-4.1 | Locate rooms on indoor maps | | Completed |
| US-4.2 | Show Shortest Indoor Path | | Completed |
| US-4.3 | Support Accessibility Routes | | Completed |
| US-4.4 | Highlight Indoor Points of Interest | | Pushed to Sprint 6 |
| US-4.5 | Navigation Between Floors | | Pushed to Sprint 6 |
| US-4.6 | Inter-Campus Navigation (indoor navigation) | | Pushed to Sprint 6 |
| **Total Planned** | | | |
| **Completed** | | | |

---

## Project Velocity after Sprint 5

Project velocity after Sprint 5: **18**

(All 18 planned story points were completed during this sprint. Epic 4 Indoor Navigation was researched and planned during this sprint but no implementation was undertaken; the full implementation was scoped for Sprint 6.)

---

## Implementation Overview

- All features were implemented through Pull Requests.
- Each PR included a clear description and referenced the associated issue.
- At least one team member reviewed each PR before merging.
- High-priority bug fixes were reviewed and merged as priority items ahead of feature work.
- CI checks were required prior to merge approval.

This ensured controlled feature integration and code quality validation throughout the sprint.

---

## Sprint 5 Outcome

Sprint 5 successfully delivered the active outdoor navigation experience as its primary feature, resolving the highest-priority open issue in the backlog. Users can now receive real-time turn-by-turn instructions, have their position tracked against the active route, and receive an arrival confirmation when they enter the destination building's polygon footprint. The four high-priority bugs introduced by Sprint 4's integrations were all closed, restoring stability to the ETA display, Next Class pill, Calendar authentication flow, and multimodal route rendering.

The indoor navigation planning conducted during this sprint produced no implementation but yielded detailed task breakdowns covering A\* pathfinding, cross-floor navigation, building-specific JSON floor plans, and the indoor→outdoor→indoor journey orchestrator. This groundwork directly enabled the complete Epic 4 delivery in Sprint 6 via PR #388.