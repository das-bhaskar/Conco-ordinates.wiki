# Sprint 3 – Mockups & UI Iterations

## Purpose
This page contains the UI mockups created or updated during Sprint 3. The mockups were created for user stories planned to be implemented in Sprint 4. Sprint 4 focuses on administrative and scheduling workflows, calendar navigation, and event details views.

<h2 align="center">Sprint 3 – UI Mockups</h2>

<hr/>
<h3>User Story 3.1: Connect to Google Calendar</h3>
<b>Primary Personas: Alexis Leblanc(biology student), Jordan Moreau(mechanical student), and Mohamed El-Hassan(Fine Arts Student), all have access to authentication process to eliminate the friction of manual schedule input.</b>

<p align="center">
  <img width="1025" height="682" alt="Screenshot (372)" src="https://github.com/user-attachments/assets/bb7cb51f-6ae9-4a5b-8860-f273f3faeb24" />
</p>
<div align="center" style="max-width: 650px; margin: 0 auto;">
<b>Description:</b><br/>
This schedule screen uses a burgundy-accented weekly navigator to highlight the current date while prompting users to sync their external data. Through a prominent "Connect" button and a clear bottom navigation bar, it bridges the gap between a user's Google Calendar and a localized map interface.
</div>

<hr/>

<h3>User Story 3.2: Multiple Calendar Support</h3>
<b>Primary Personas: Alexis Leblanc(biology student), Yuki Tanaka(business student), and Dr. Alex Thompson(professor), all have access to data personalization and filtering, allowing them to isolate academic priorities from personal or extracurricular noise.</b>

<p align="center">
<img width="1140" height="677" alt="Screenshot (376)" src="https://github.com/user-attachments/assets/f321d77f-540f-47a2-ab6f-4df8bbf5a8a2" />
</p>

<div align="center" style="max-width: 650px; margin: 0 auto;">
<b>Description:</b><br/>
This selection interface allows users to choose a specific email account or calendar source to sync their academic courses with the application's scheduling system. The design maintains a clean list format with a clear header, ensuring a seamless transition from account authentication to active data display.
</div>

<hr/>

<h3>User Story 3.3: Find classroom from next calendar event</h3>
<b>Primary Personas: Jordan Moreau(mechanical student), Sara Washington(4th Year student), and Maria Gonzalez(office worker), all have access to spatial awareness by digitally linking a timestamped event to a precise physical coordinate on the Concordia map.</b>

<p align="center">
<img width="897" height="810" alt="Screenshot (373)" src="https://github.com/user-attachments/assets/90ec930e-7fc8-464a-b470-c14de2ba35ff" />

  <img width="700" height="600" alt="Calendar Overview Page"
       src="https://github.com/user-attachments/assets/ed598cf5-e0ab-4510-a70f-9eb579323813" />

</p>

<div align="center" style="max-width: 650px; margin: 0 auto;">
<b>Description:</b><br/>
These views provide detailed information for selected scheduled entries within the calendar interface. They present contextual metadata such as title, time range, and location using an overlay and/or a persistent detail panel. From a technical standpoint, the UI binds selection state to the active calendar entity and retrieves event-specific data from backend scheduling services to support inspection and coordination workflows.
</div>

<hr/>
<h3>User Story 3.4: Generate Directions to Next Class </h3>
<b>Primary Personas: Alexis Leblanc(biology student), Jordan Moreau(mechanical student), and Sara Washington(4th Year student), all have access to real-time, adaptive guidance that calculates the most efficient or accessible route based on the user's current GPS location and immediate deadline.</b>

<p align="center">
  <img width="600" height="550" alt="Administrative Map Overview"
       src="https://github.com/user-attachments/assets/c4aa9555-50ed-4c4f-83b6-91e8bb1f4c62" />
</p>

<div align="center" style="max-width: 650px; margin: 0 auto;">
<b>Description:</b><br/>
This screen provides a map-centric administrative view for monitoring spatial entities within the system. It extends the core map functionality with privileged controls, enabling administrators to inspect locations and navigate to related operational features. The interface consumes secured backend endpoints for retrieving location data and overlays administrative UI components on top of the map layer.
</div>

<hr/>





<h3 align="center">Sprint 3 – UI Summary</h3>
<div align="center" style="max-width: 700px; margin: 0 auto;">
The Sprint 3 mockups focus on operational workflows centered around scheduling and calendar navigation, supported by an administrative map overview. These interfaces introduce time-based coordination features and privileged views that extend the core user-facing experience. Architecturally, Sprint 3 emphasizes temporal state management, protected routing, and secure integration with backend scheduling services.


</div>