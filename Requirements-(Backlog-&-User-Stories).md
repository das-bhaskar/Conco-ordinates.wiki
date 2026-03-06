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
## Requirements Decision: Requirement 3 Selected over Requirement 4

For the **“Directions to My Next Class”** feature, two alternative implementation approaches were considered:

1. **Google Calendar Integration**
2. **Concordia Open Data API Integration**

After evaluating both options, the team decided to proceed with **Google Calendar Integration (Option 3)**.

### Reasons for Choosing Google Calendar

**1. Personalized Scheduling**  
Google Calendar reflects the user’s personal schedule. Students typically store their classes, labs, tutorials, and other commitments in their calendar. By integrating with Google Calendar, the application can determine the **next upcoming class based on the user’s actual schedule**.

**2. Easier Retrieval of Upcoming Events**  
The Google Calendar API provides built-in functionality to retrieve the **next upcoming event based on the current time**, which simplifies the process of identifying the next class.

**3. Reduced Data Processing**  
Using the Concordia Open Data API would require additional steps such as:
- Retrieving course schedules
- Determining the next class based on time

Since Google Calendar already contains the user's finalized schedule, it reduces the amount of data processing required by the application.

**4. Real-Time Updates**  
Calendar events are maintained by the user and automatically updated. If a class time or location changes, the calendar event can be updated immediately, ensuring the application always uses **current scheduling information**.

**5. User Control Over Calendars**  
Users can choose which calendars to include (for example, a calendar containing only course events). This provides flexibility and allows the application to accurately determine the next class.

### Conclusion

Because Google Calendar provides **personalized schedules, simpler event retrieval, real-time updates, and reduced implementation complexity**, the team chose to integrate with the **Google Calendar API** to implement the **“Directions to My Next Class”** feature.