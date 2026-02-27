printf "> ⚠️ This page has been reorganized.\n>\n> Please start here: [[Requirements (Backlog & User Stories)]]\n\n---\n\n" | cat - Requirements.md > temp && mv temp Requirements.md

# Product Backlog

## Overview

This page documents the Product Backlog for Conco-ordinates.

User stories are grouped into EPICs and each user story within the EPIC has an increment ID.

All detailed descriptions and acceptance criteria are maintained as GitHub Issues labeled `user-story`.

---

# EPIC #1 – Explore the Campus Map

**Description:** This epic covers all functionality related to exploring Concordia’s campus maps.

| User Story ID | Title | GitHub Issue |
|---------------|--------|--------------|
| US-1.1 | View SGW campus map | #9 |
| US-1.2 | View Loyola campus map | #28 |
| US-1.3 | Model the shapes for campus buildings | #10 |
| US-1.4 | Toggle Button to switch between both campuses | #11 |
| US-1.5 | Show the current building | #12 |
| US-1.6 | Display building information pop-up | #13 |

---

# EPIC #2 – Outdoor directions

**Description:** This epic focuses on generating outdoor navigation routes between buildings on and across campuses

| User Story ID | Title | GitHub Issue |
|---------------|--------|--------------|
| US-2.1 | Building Selection for Routing | #14 |
| US-2.2 | Use current location as start | #15 |
| US-2.3 | Show outdoor directions on map | #16 |
| US-2.4 | Inter-Campus Navigation | #17 |
| US-2.5 | Support multiple transportation methods | #33 |
| US-2.6 | Support Concordia Shuttle Service | #37 |
| US-2.7 | Determine Concordia Shuttle availability | #34 |
| US-2.8 | Determine nearest shuttle stop | #36 |

---

# EPIC #3 – Smart Class Scheduling

**Description:** This epic enables users to automatically generate directions to their next class by integrating with Google Calendar. 

| User Story ID | Title | GitHub Issue |
|---------------|--------|--------------|
| US-3.1 | Google Calendar Integration | #48 |
| US-3.2 | Multiple Calendar Support | #49 |
| US-3.3 | Classroom location Extraction | #50 |
| US-3.4 | Generate Directions to Next Class | #51 |

---

# EPIC #4 – Indoor Navigation

**Description:** This epic addresses indoor navigation within campus buildings.

| User Story ID | Title | GitHub Issue |
|---------------|--------|--------------|
| US-4.1 | Locate rooms on indoor maps | #18 |
| US-4.2 | Show Shortest Indoor Path | #19 |
| US-4.3 | Support Accessibility Routes | #20 |
| US-4.4 | Highlight Indoor Points of Interest | #21 |
| US-4.5 | Navigation Between Floors | #22 |
| US-4.6 | Inter-Campus Navigation (indoor navigation) | #23 |
| US-4.7 | Inter-Building Navigation | #27 |

---

# EPIC #5 – Outdoor Points of Interest

**Description:** This epic enables users to discover and navigate to outdoor points of interest near the campus, such as restaurants and coffee shops.

| User Story ID | Title | GitHub Issue |
|---------------|--------|--------------|
| US-5.1 | Locate outdoor point of interest | #24 |
| US-5.2 | Directions to Outdoor POIs | #25 |

---

# Backlog Access

All user stories are available via the GitHub Issues page using the `user-story` label:

https://github.com/das-bhaskar/Conco-ordinates/issues?q=label%3Auser-story

---
## Requirements Decision: Requirement 4 Selected over Requirement 3

After reviewing the project scope, technical feasibility, and alignment with user needs, the team decided to proceed with **Requirement 4** instead of **Requirement 3**.

### Rationale
- Requirement 4 provides greater value to users by directly supporting the core navigation use cases of the system.
- The implementation of Requirement 4 aligns better with the current architecture and available development resources.
- Requirement 3 was deprioritized due to its higher complexity relative to its impact on primary user workflows.

### Impact
- Sprint planning and feature implementation from Sprint 3 onward focus on Requirement 4.
- UI mockups and backend services were adjusted to reflect this decision.
- Requirement 3 may be reconsidered in a future iteration if time and resources permit.

