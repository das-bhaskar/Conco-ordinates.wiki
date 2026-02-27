# Sprint 3 – Mockups & UI Iterations

## Purpose
This page contains the UI mockups created or updated during Sprint 3. Sprint 3 focuses on administrative and scheduling workflows, calendar navigation, and event details views.

<h2 align="center">Sprint 3 – UI Mockups</h2>

<h3 align="center">Page Types</h3>
<p align="center">
Administrative Map Overview · Administrative Home Page · Schedule Management Page · Calendar Overview Page · Monthly Calendar View · Event Details Views
</p>

<hr/>

<h3 align="center">Administrative Map Overview</h3>
<p align="center">
  <img width="203" height="431" alt="Administrative Map Overview"
       src="https://github.com/user-attachments/assets/98914733-33ed-4811-a342-709a10ba379e" />
</p>
<div align="center" style="max-width: 650px; margin: 0 auto;">
  <b>Description:</b><br/>
  This screen provides a map-centric administrative view for monitoring spatial entities within the system. It extends the core map functionality with privileged controls, enabling administrators to inspect locations and navigate to related operational features. The interface consumes secured backend endpoints for retrieving location data and overlays administrative UI components on top of the map layer.
</div>

<hr/>

<h3 align="center">Schedule Management Page</h3>
<p align="center">
  <img width="204" height="433" alt="Schedule Management Page"
       src="https://github.com/user-attachments/assets/c8da295c-d902-40db-9099-c676cf4b7e5b" />
</p>
<div align="center" style="max-width: 650px; margin: 0 auto;">
  <b>Description:</b><br/>
  This interface provides a calendar-based view for planning and monitoring scheduled activities. It allows users to navigate time ranges and inspect scheduled entries. The page synchronizes frontend calendar components with backend scheduling services to maintain temporal state and support operational coordination.
</div>

<hr/>

<h3 align="center">Calendar Overview Page</h3>
<p align="center">
  <img width="201" height="432" alt="Calendar Overview Page"
       src="https://github.com/user-attachments/assets/5499449e-b216-4de5-ad38-8375068220af" />
</p>
<div align="center" style="max-width: 650px; margin: 0 auto;">
  <b>Description:</b><br/>
  This page presents a high-level calendar overview of scheduled items across a selected date range. Users can visually inspect time slots and navigate between dates. From a technical standpoint, the interface manages calendar state and synchronizes date navigation with backend scheduling endpoints.
</div>

<hr/>

<h3 align="center">Event Details Views</h3>

<table align="center">
  <tr>
    <td align="center">
      <img width="203" height="433" alt="Scheduled Event Details View"
           src="https://github.com/user-attachments/assets/94f78436-9d25-498b-a6a3-d4f9dc97b045" />
    </td>
    <td align="center" style="padding-left: 24px;">
      <img width="203" height="433" alt="Schedule with Event Details View"
           src="https://github.com/user-attachments/assets/c78112e9-e99a-4558-9a8e-6783cfc860a0" />
    </td>
  </tr>
</table>

<div align="center" style="max-width: 650px; margin: 12px auto 0;">
  <b>Description:</b><br/>
  These views provide detailed information for selected scheduled entries within the calendar interface. They present contextual metadata such as title, time range, and location using an overlay and/or a persistent detail panel. From a technical standpoint, the UI binds selection state to the active calendar entity and retrieves event-specific data from backend scheduling services to support inspection and coordination workflows.
</div>

<hr/>

<h3 align="center">Sprint 3 – UI Summary</h3>
<div align="center" style="max-width: 700px; margin: 0 auto;">
  The Sprint 3 mockups focus on operational workflows centered around scheduling and calendar navigation, supported by an administrative map overview. These interfaces introduce time-based coordination features and privileged views that extend the core user-facing experience. Architecturally, Sprint 3 emphasizes temporal state management, protected routing, and secure integration with backend scheduling services.
</div>