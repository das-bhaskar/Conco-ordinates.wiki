# 6.4 System / End-to-End Tests

## Automation Tools

Following team discussions and project requirements clarification, we decided to transition from Espresso to Maestro for our end-to-end tests. While Espresso is a strong testing tool for Android code bases, it does not natively support test recordings which is a big part of our tests requirements. On the other hand, Maestro offers built-in support for recording test runs, making it easy to demonstrate test execution and document results. This change allows us to better meet the project requirements while maintaining good testing coverage.

## Structure

Every test follows the following structure:

```yaml
# [US-00]: This annotation refences the User Story that is being tested.
# 
# [Optional] This comment states that particular US does not have its own flow since it is tested implicitly.

appId: com.example.myapplication
---
# Test implementation
```

## Example (US-1.3)

```yaml
# US-1.3: As a Student, when I am looking at the outdoor campus map, I want that all the campus buildings have distinct shapes so that I can easily distinguish them from the city buildings.
# US-1.4: As a campus map user, I want to easily switch between SGW and Loyola campuses, so that I can quickly navigate between them.
#
# This test covers both user stories 1.3 and 1.4. Implementing an e2e test for US-1.4 would be redundant since it
# is tested through US-1.3 e2e test.

appId: com.example.myapplication
---
# Set user location out of campus (Starbucks, Brossard)
- setLocation:
    latitude: 45.4377
    longitude: -73.47379
- launchApp:
    clearState: true
- assertVisible:
    text: "Search buildings or addresses..."
- assertVisible:
    text: "SGW"
- assertVisible:
    text: "LOY"
- assertVisible:
    text: "Map"
- assertVisible:
    text: "Schedule"

- tapOn:
    point: "80%, 83%"
- waitForAnimationToEnd:
    timeout: 5000

- tapOn:
    text: "SGW"
- waitForAnimationToEnd:
    timeout: 5000

- assertVisible:
    text: "Search buildings or addresses..."
- assertVisible:
    text: "SGW"
- assertVisible:
    text: "LOY"
- assertVisible:
    text: "Map"
- assertVisible:
    text: "Schedule"

- tapOn:
    text: "LOY"
- waitForAnimationToEnd:
    timeout: 5000

- assertVisible:
    text: "Search buildings or addresses..."
- assertVisible:
    text: "SGW"
- assertVisible:
    text: "LOY"
- assertVisible:
    text: "Map"
- assertVisible:
    text: "Schedule"

- tapOn:
    text: "SGW"
- waitForAnimationToEnd:
    timeout: 5000

- assertVisible:
    text: "Search buildings or addresses..."
- assertVisible:
    text: "SGW"
- assertVisible:
    text: "LOY"
- assertVisible:
    text: "Map"
- assertVisible:
    text: "Schedule"

- tapOn:
    point: "80%, 83%"
- waitForAnimationToEnd:
    timeout: 5000
```

## Recordings

## EPIC 1

## E2E Test Scenario 1 – Display SGW Campus

User Story: **US-1.1: As a Student, I want the ability to access the map of SGW Campus so I can easily navigate within the campus.**

Steps:

1. Set the user location outside campus.
2. Launch the app with a clean state.
3. Verify that the main map screen loads correctly.
4. Tap the recenter button.
5. Switch to the **SGW** campus view.
6. Confirm that the map and main navigation elements are still visible.  

Recording evidence:
[US-1.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_1.mp4) 

---

## E2E Test Scenario 2 – Display Loyola Campus

User Story: **US-1.2: As a Student, I want the ability to access the map of Loyola Campus so I can easily navigate within the Loyola campus.**

Steps:

1. Set the user location outside campus.
2. Launch the app with a clean state.
3. Verify that the main map screen loads correctly.
4. Tap the recenter button.
5. Switch to the **LOY** campus view.
6. Confirm that the map and main navigation elements are still visible.  

Recording evidence:
[US-1.2 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_2.mp4)

---

## E2E Test Scenario 3 – Display Building Shapes and switch between campuses

User Story: **US-1.3: As a Student, when I am looking at the outdoor campus map, I want that all the campus buildings have distinct shapes so that I can easily distinguish them from the city buildings.**<br>
User Story: **US-1.4: As a campus map user, I want to easily switch between SGW and Loyola campuses, so that I can quickly navigate between them.**

Steps:

1. Set the user location outside campus.
2. Launch the app with a clean state.
3. Verify that the main map screen loads correctly.
4. Tap the recenter button.
5. Switch to **SGW** and confirm the map is displayed.
6. Switch to **LOY** and confirm the map is displayed.
7. Switch back to **SGW** and confirm the map is displayed.
8. Recenter the map again. 

Recording evidence:
[US-1.3 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_3.mp4)

---

## E2E Test Scenario 4 – Display Current Position

User Story: **US-1.5: As a campus map user, I want the map to show the building I am currently located in, so that I know my current position on campus.**

Steps:

1. Start with the user located outside campus.
2. Launch the app and verify the main map screen loads.
3. Recenter and switch to the **SGW** campus.
4. Update the user location to **Hall Building**.
5. Relaunch the app and allow the new location to load.
6. Verify the main map screen is visible.
7. Tap the recenter button to show the user’s current building.

Recording evidence:
[US-1.5 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_5.mp4)

---

## E2E Test Scenario 5 – Display Building Popup

User Story: **US-1.6: As a campus map user, I want to see additional information for each building, so that I can learn more about campus facilities.
**

Steps:

1. Set the user location to the Loyola campus.
2. Launch the app and verify the main map screen loads.
3. Switch to the **SGW** campus.
4. Tap on **Hall Building**.
5. Verify that the building information panel appears with details and actions.
6. Close the panel and confirm the map screen is visible again. 

Recording evidence:
[US-1.6 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_6.mp4)

---
## EPIC 2

## E2E Test Scenario 1 – Display Route and current building

User Story: **US-2.1: As a user, I want to select my start and destination points by either typing a building name or clicking a building on the map, so that I can plan my route with minimal effort.**<br>
User Story: **US-2.2: As a campus map user, I want my current building to be used as the starting point, so that I don't have to manually select it.**

Steps:

1. Start with the user located outside campus.
2. Launch the app and verify the main map screen loads.
3. Use the search bar to find **Vanier Library**.
4. Open directions and verify the destination is selected while the current position is used as the starting point.
5. Change the travel mode and confirm route options are available.
6. Restart with the user located at Loyola campus.
7. Switch to **SGW** and tap on **Hall Building** directly from the map.
8. Open directions and verify the destination and starting point are set correctly.
9. Change the travel mode and confirm the route can be started.  

Recording evidence:
[US-2.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_1.mp4)

---

## E2E Test Scenario 2 – Display Outdoor Directions

User Story: **US-2.3: As a campus map user, I want directions to be shown on the map, so that I can visually follow the route.** <br>
User Story: **US-2.4: As a campus map user, I want to get directions between SGW and Loyola campuses, so that I can travel between campuses.**

Steps:

1. Set the user location to the Loyola campus.
2. Launch the app and verify the main map screen loads.
3. Search for **Henry F. Hall Building**.
4. Open the directions panel for the selected building.
5. Verify the start point, destination, and travel mode options are displayed.
6. Select **Drive** mode.
7. Start the route and confirm directions are shown on the map.

Recording evidence:
[US-2.3 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_3.mp4)

---

## E2E Test Scenario 3 – Support multiple modes of transportation

User Story: **US-2.5: As a campus map user, I want to be able to choose between walking, driving, and public transportation, so that I can travel using my preferred method based on the weather or my schedule.**

Steps:

1. Start with the user located outside campus.
2. Launch the app and verify the main map screen loads.
3. Search for **Vanier Library** and open directions.
4. Verify the available travel modes are displayed.
5. Switch between **Drive**, **Transit**, **Shuttle**, and **Walk**.

Recording evidence:
[US-2.5 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_5.mp4)

---

## E2E Test Scenario 4 – Support Concordia Shuttle Service

User Story: **US-2.6: As a campus map user, I want shuttle service routes to be displayed, so that I can efficiently use the Concordia Shuttle.**<br>
User Story: **US-2.7: As a campus map user, I want the application to determine shuttle availability based on the current time, so that I only see shuttle routes when the service is operating.**<br>
User Story: **US-2.8: As a campus map user, I want the nearest shuttle stop to be identified, so that I know where to board.**

Steps:

1. Set the user location to the Loyola campus.
2. Launch the app and verify the main map screen loads.
3. Search for **Henry F. Hall Building** and open directions.
4. Select **Shuttle** as the travel mode.
5. Verify either the shuttle is unavailable at the current time or the nearest shuttle stop is displayed. 

Recording evidence:
[US-2.6 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_6.mp4)

---

## EPIC 3

## E2E Test Scenario 1 – Connect to Google Calendar and display multiple calendars

User Story: **US-3.1: As a student, I want to connect my Google Calendar, so that the app can automatically find my next class location and show me how to get there.**<br>
User Story: **US-3.2: As a student with multiple Google calendars, I want to select specific calendars as the data source for my classes so that my navigation is only based on my academic schedule and not my personal events.**

Steps:

1. Launch the app and verify the main screen loads.
2. Open the **Schedule** tab.
3. Tap **Connect** to link a Google account.
4. Select the Google account to connect.
5. Verify the **Choose a Calendar** screen appears.
6. Select the desired calendar as the data source.
7. Confirm that the schedule view loads successfully.  

Recording evidence:
[US-3.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_3_1.mp4)

---

## E2E Test Scenario 2 – Display Next Class

User Story: **US-3.3: As a student, I want the app to automatically identify my classroom from my next calendar event, so that I don't have to manually look up where my next class is located.** 

Steps:

1. Launch the app and verify the main screen loads.
2. Open the **Schedule** tab.
3. Connect the Google account and select the calendar.
4. Open the next class event (**SOEN 345 Lab**).
5. Verify that the app displays the classroom details automatically.
6. Tap **Navigate** to open directions to the class location.
7. Verify the available travel modes and route information.
8. Start the trip and confirm navigation begins. 

Recording evidence:
[US-3.3 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_3_3.mp4)

---

## E2E Test Scenario 3 – Directions to Next Class

User Story: **US-3.4: As a student, I want the app to automatically generate a route to my next class based on my current location and the time, so that I can reach my classroom efficiently without manual searching.**

Steps:

1. Launch the app and verify the main screen loads.
2. Open the **Schedule** tab.
3. Connect the Google account and select the calendar.
4. Return to the **Map** view.
5. Select the next class event (**SOEN 345 Lab**).
6. Verify that directions to the class are generated automatically.
7. Confirm the available travel modes and route details.
8. Start the trip and confirm navigation begins.

Recording evidence:
[US-3.4 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_3_4.mp4)

---

## EPIC 4

## E2E Test Scenario 1 – Show rooms on Indoor map

User Story: **US-4.1: As a student, I want to be able to search for specific room numbers on the indoor map, so that I can see exactly where my destination is within the building layout.**

Steps:

1. Launch the app and switch to the **SGW** campus.
2. Select **Henry F. Hall Building** from the map.
3. Open the **Indoor** view.
4. Navigate through multiple floors on the indoor map.
5. Verify that the correct floor is shown each time.
6. Return to the building information screen. 

Recording evidence:
[US-4.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_4_1.mp4)

---

## E2E Test Scenario 2 – Display Shortest Path and points of interest, Switch between different floors and support path for students with disability

User Story: **US-4.2: As a student, I want to be able to get direction on the shortest path to get to a certain room, so that I can save time and do my stuff.**<br>
User Story: **US-4.3: As a student with disabilities, I want to be able to get direction on the path that I can take physically with my disability, so that I can get to the room I want to go.**<br>
User Story: **US-4.4: As a student, I want to see when I am looking at an indoor map different point of interest like (washrooms, water fountains, stairs, elevators), so I know quickly where are located all those point of interest.**<br>
User Story: **US-4.5: As a student, I want to be able to get direction between rooms in different floor, so that I can conveniently plan my trip between room without constantly replanning route on each floor.**

Steps:

1. Set the user location to **Hall Building** and launch the app.
2. Switch to the **SGW** campus and open **Henry F. Hall Building**.
3. Enter the **Indoor** view and move to **Floor 8**.
4. Select room **H-859** as the destination.
5. Enter **H-110** as the starting room and enable the accessibility/disability route option.
6. Start navigation and follow the indoor route prompts.
7. Confirm the floor transition and continue until arrival.
8. Finish the trip. 

Recording evidence:
[US-4.2 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_4_2.mp4)

---

## E2E Test Scenario 3 – Indoor Direction between both campuses

User Story: **US-4.6: As a student, I want to see a single route from a room on one campus to a room on the other, so that I don't have to restart my navigation mid-trip.**

Steps:

1. Set the user location to **Hall Building** and launch the app.
2. Search for **CC-101** as the destination room.
3. Enter the current room (**H-110**) as the starting point.
4. Start indoor navigation and follow the prompts to the building exit.
5. Continue with outdoor navigation between campuses.
6. Change the user location to the destination campus and continue the route.
7. Enter the destination building and follow the indoor directions to the room.
8. Confirm arrival and finish the trip.

Recording evidence:
[US-4.6 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_4_6.mp4)

---

## EPIC 5

## E2E Test Scenario 1 – Locate outdoor points of interest

User Story: **US-5.1: As a student, I want to locate the nearest outdoor Points of interest (restaurants, coffee shops, etc.) so that I can quickly know where to eat, to get coffee, etc.**

Steps:

1. Set the user location near the SGW campus and launch the app.
2. Verify that the main map screen loads correctly.
3. Switch to the **SGW** campus.
4. Open the **Nearby Places** panel.
5. Select the visible filters: **Cafe**, **Restaurant**, and **Pharmacy**.
6. Swipe horizontally through the filter row to reveal more categories.
7. Select additional filters such as **Grocery**, **Gym**, and **ATM**.
8. Confirm that the requested nearby place categories can be accessed through the filter panel.  

Recording evidence:
[US-5.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_5_1.mp4)
https://github.com/user-attachments/assets/e3f5823b-f1d6-4651-84a3-284518455e44

---

## E2E Test Scenario 2 – Directions to outdoor points of interest

User Story: **US-5.2: As a student, I want to get directions to an outdoor point of interest so that I can easily navigate to it.**


Steps:

1. Set the user location near the SGW campus and launch the app.
2. Verify that the main map screen loads correctly.
3. Switch to the **SGW** campus.
4. Open the **Nearby Places** panel.
5. Select **RBC Royal Bank ATM** from the list of nearby places.
6. Tap **Get Directions**.
7. Start the route and confirm navigation begins.

Recording evidence:
[US-5.2 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_5_2.mp4)

