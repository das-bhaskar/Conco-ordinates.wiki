# Sprint 5 (March 9 – March 22)

## Sprint Goal

Deliver active outdoor navigation as the core feature of Sprint 5, resolve all outstanding high-priority bugs affecting navigation and calendar functionality, conduct initial usability testing sessions to gather user feedback, and begin early exploratory planning for Epic 4 indoor navigation.

---

## Scope

- Implementation of active turn-by-turn outdoor navigation with live GPS tracking.
- Resolution of all high-priority bugs identified after Sprint 4 integration.
- Usability testing sessions to evaluate existing feature flows.
- Early experimental planning and scoping for Epic 4 (Indoor Navigation).
- Preliminary Sprint 6 backlog refinement based on indoor navigation research.

---

## Sprint 5 Summary

Sprint 5 focused on delivering the active navigation feature set and restoring stability to features introduced in Sprint 4. The primary deliverable was the implementation of outdoor turn-by-turn navigation (Feature Request #299), which replaced the static map view with a dynamic, state-aware navigation experience backed by the Google Directions API. This included real-time route regeneration, polygon-based building arrival detection, dynamic camera bearing control, and a custom `NavigationOverlay` UI component.

In parallel, the team resolved four high-priority bugs that had been reported after the Sprint 4 merge. These bugs affected core user-facing features: ETAs were not updating after being initially retrieved (#308), the "Next Class" pill was not rendering after recent merges (#309), no error message was shown to users on failed Google Calendar authentication (#307), and the active route was displaying only the shuttle bus segment rather than the complete multimodal path (#305). All four were resolved within the sprint.

The team also conducted early usability evaluations of the existing feature set to identify pain points ahead of the final sprint. Separately, the team began exploratory planning for Epic 4 Indoor Navigation — researching A* pathfinding on indoor graphs, floor-plan JSON formats, and cross-floor navigation state machines. Three user stories (US-4.1, US-4.2, US-4.3) were opened and partially scoped during this sprint but remained incomplete at the end of the sprint window and were carried into Sprint 6 for full implementation.

---

## Challenges Faced During Sprint 5

### 1. Complexity of Polygon-Based Arrival Detection
Implementing a reliable "Destination Reached" trigger required moving away from a simple radius check around a building's centre point to a polygon-containment test using the building's actual footprint. Coordinating this correctly within the existing `NavigationEngine` and `MapViewModel` architecture required several review-driven iterations, including fixing a camera bearing snap-to-North bug that occurred during the final approach.

### 2. High-Priority Bug Backlog
Four high-priority bugs surfaced after Sprint 4's integration, all affecting prominently visible features. Addressing them consumed a significant portion of the sprint's available capacity and required careful coordination to avoid introducing regressions into recently stabilised code.

### 3. Indoor Navigation Research Scope
Early investigation into Epic 4 revealed that indoor navigation is substantially more complex than originally scoped. Requirements around cross-floor pathfinding, accessibility transfer preferences, and the indoor→outdoor→indoor journey state machine were identified during planning, which caused the initial indoor user stories (US-4.1, US-4.2, US-4.3) to remain incomplete at the close of the sprint. They were rescheduled into Sprint 6 with a more detailed task breakdown.

### 4. MVVM Boundary Enforcement During Navigation
The initial implementation of `NavigationOverlay` passed the full `MapViewModel` into the composable, which reviewers correctly identified as an MVVM violation. Resolving this during code review required backtracking on the composable's API design, adding time to the PR cycle for PR #301.

---

## Sprint 5 User Stories

| User Story ID | Description | Story Points | Status |
|---------------|-------------|-------------|--------|
| #299 | Add Active Outdoor Navigation | 8 | Completed |
| #308 | BUG: ETA never updates once retrieved | 3 | Completed |
| #307 | BUG: No message on failed Calendar auth | 2 | Completed |
| #305 | BUG: Route only shows shuttle segment | 3 | Completed |
| #309 | BUG: Next class pill not showing | 2 | Completed |
| US-4.1 | Locate rooms on indoor maps | 5 | Pushed to Sprint 6 |
| US-4.2 | Show shortest indoor path | 8 | Pushed to Sprint 6 |
| US-4.3 | Support accessibility routes | 8 | Pushed to Sprint 6 |
| **Total Planned** | | **39** | |
| **Completed** | | **18** | |

---

## Project Velocity after Sprint 5

Project velocity after Sprint 5: **18**

(18 story points were completed during this sprint. The three indoor navigation user stories — US-4.1, US-4.2, and US-4.3 — were started but **pushed to Sprint 6** after early research revealed that the full scope of Epic 4 required a substantially more complex implementation than originally estimated.)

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

The indoor navigation user stories initiated this sprint were not completed within the sprint window. This was expected given the scope discovered during planning — Epic 4 requires a full A\* pathfinding engine, a cross-floor navigation state machine, building-specific JSON floor plans, and an indoor→outdoor→indoor journey orchestrator. The early research and scoping work conducted in Sprint 5 provided the detailed task breakdowns that enabled Sprint 6 to deliver the complete Epic 4 implementation in a single, well-structured PR (PR #388).