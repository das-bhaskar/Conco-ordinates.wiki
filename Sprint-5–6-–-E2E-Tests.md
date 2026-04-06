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

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
[US-1.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_1.mp4) 

---

## E2E Test Scenario 2 – Display Loyola Campus

User Story: **US-1.2: As a Student, I want the ability to access the map of Loyola Campus so I can easily navigate within the Loyola campus.**

Steps:

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
[US-1.2 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_2.mp4)

---

## E2E Test Scenario 3 – Display Building Shapes and switch between campuses

User Story: **US-1.3: As a Student, when I am looking at the outdoor campus map, I want that all the campus buildings have distinct shapes so that I can easily distinguish them from the city buildings.**<br>
User Story: **US-1.4: As a campus map user, I want to easily switch between SGW and Loyola campuses, so that I can quickly navigate between them.**

Steps:

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
[US-1.3 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_3.mp4)

---

## E2E Test Scenario 4 – Display Current Position

User Story: **US-1.5: As a campus map user, I want the map to show the building I am currently located in, so that I know my current position on campus.**

Steps:

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
[US-1.5 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_5.mp4)

---

## E2E Test Scenario 5 – Display Building Popup

User Story: **US-1.6: As a campus map user, I want to see additional information for each building, so that I can learn more about campus facilities.
**

Steps:

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
[US-1.6 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_6.mp4)

---
## EPIC 2

## E2E Test Scenario 1 – Display Route and current building

User Story: **US-2.1: As a user, I want to select my start and destination points by either typing a building name or clicking a building on the map, so that I can plan my route with minimal effort.**<br>
User Story: **US-2.1: As a campus map user, I want my current building to be used as the starting point, so that I don't have to manually select it.**

Steps:

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
[US-2.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_1.mp4)

---

## E2E Test Scenario 2 – Display Outdoor Directions

User Story: **US-2.3: As a campus map user, I want directions to be shown on the map, so that I can visually follow the route.** <br>
User Story: **US-2.4: As a campus map user, I want to get directions between SGW and Loyola campuses, so that I can travel between campuses.**

Steps:

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
[US-2.3 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_3.mp4)

---

## E2E Test Scenario 3 – Support multiple modes of transportation

User Story: **US-2.5: As a campus map user, I want to be able to choose between walking, driving, and public transportation, so that I can travel using my preferred method based on the weather or my schedule.**

Steps:

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
[US-2.5 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_5.mp4)

---

## E2E Test Scenario 4 – Support Concordia Shuttle Service

User Story: **US-2.6: As a campus map user, I want shuttle service routes to be displayed, so that I can efficiently use the Concordia Shuttle.**<br>
User Story: **US-2.7: As a campus map user, I want the application to determine shuttle availability based on the current time, so that I only see shuttle routes when the service is operating.**<br>
User Story: **US-2.8: As a campus map user, I want the nearest shuttle stop to be identified, so that I know where to board.**

Steps:

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
[US-2.6 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_6.mp4)

---


### EPIC 1

<u>**US-1.1**</u>: As a Student, I want the ability to access the map of SGW Campus so I can easily navigate within the campus.

[US-1.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_1.mp4)

<u>**US-1.2**</u>: As a Student, I want the ability to access the map of Loyola Campus so I can easily navigate within the Loyola campus.

[US-1.2 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_2.mp4)

<u>**US-1.3**</u>: As a Student, when I am looking at the outdoor campus map, I want that all the campus buildings have distinct shapes so that I can easily distinguish them from the city buildings.<br>
<u>**US-1.4**</u>: As a campus map user, I want to easily switch between SGW and Loyola campuses, so that I can quickly navigate between them.

[US-1.3 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_3.mp4)

<u>**US-1.5**</u>: As a campus map user, I want the map to show the building I am currently located in, so that I know my current position on campus.

[US-1.5 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_5.mp4)

<u>**US-1.6**</u>: As a campus map user, I want to see additional information for each building, so that I can learn more about campus facilities.

[US-1.6 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_1_6.mp4)

### EPIC 2

<u>**US-2.1**</u>: As a user, I want to select my start and destination points by either typing a building name or clicking a building on the map, so that I can plan my route with minimal effort.<br>
<u>**US-2.2**</u>: As a campus map user, I want my current building to be used as the starting point, so that I don't have to manually select it.

[US-2.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_1.mp4)

<u>**US-2.3**</u>: As a campus map user, I want directions to be shown on the map, so that I can visually follow the route.<br>
<u>**US-2.4**</u>: As a campus map user, I want to get directions between SGW and Loyola campuses, so that I can travel between campuses.

[US-2.3 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_3.mp4)

<u>**US-2.5**</u>: As a campus map user, I want to be able to choose between walking, driving, and public transportation, so that I can travel using my preferred method based on the weather or my schedule.

[US-2.5 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_5.mp4)

<u>**US-2.6**</u>: As a campus map user, I want shuttle service routes to be displayed, so that I can efficiently use the Concordia Shuttle.<br>
<u>**US-2.7**</u>: As a campus map user, I want the application to determine shuttle availability based on the current time, so that I only see shuttle routes when the service is operating.<br>
<u>**US-2.8**</u>: As a campus map user, I want the nearest shuttle stop to be identified, so that I know where to board.

[US-2.6 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_2_6.mp4)

### EPIC 3

<u>**US-3.1**</u>: As a student, I want to connect my Google Calendar, so that the app can automatically find my next class location and show me how to get there.<br>
<u>**US-3.2**</u>: As a student with multiple Google calendars, I want to select specific calendars as the data source for my classes so that my navigation is only based on my academic schedule and not my personal events.

[US-3.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_3_1.mp4)

<u>**US-3.3**</u>: As a student, I want the app to automatically identify my classroom from my next calendar event, so that I don't have to manually look up where my next class is located.

[US-3.3 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_3_3.mp4)

<u>**US-3.4**</u>: As a student, I want the app to automatically generate a route to my next class based on my current location and the time, so that I can reach my classroom efficiently without manual searching.

[US-3.4 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_3_4.mp4)

### EPIC 4

<u>**US-4.1**</u>: As a student, I want to be able to search for specific room numbers on the indoor map, so that I can see exactly where my destination is within the building layout.

[US-4.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_4_1.mp4)

<u>**US-4.2**</u>: As a student, I want to be able to get direction on the shortest path to get to a certain room, so that I can save time and do my stuff.<br>
<u>**US-4.3**</u>: As a student with disabilities, I want to be able to get direction on the path that I can take physically with my disability, so that I can get to the room I want to go.<br>
<u>**US-4.4**</u>: As a student, I want to see when I am looking at an indoor map different point of interest like (washrooms, water fountains, stairs, elevators), so I know quickly where are located all those point of interest.<br>
<u>**US-4.5**</u>: As a student, I want to be able to get direction between rooms in different floor, so that I can conveniently plan my trip between room without constantly replanning route on each floor.

[US-4.2 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_4_2.mp4)

<u>**US-4.6**</u>: As a student, I want to see a single route from a room on one campus to a room on the other, so that I don't have to restart my navigation mid-trip.

[US-4.6 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_4_6.mp4)

### EPIC 5

<u>**US-5.1**</u>: As a student, I want to locate the nearest outdoor Points of interest (restaurants, coffee shops, etc.) so that I can quickly know where to eat, to get coffee, etc.

[US-5.1 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_5_1.mp4)

<u>**US-5.2**</u>: As a student, I want to get directions to an outdoor point of interest so that I can easily navigate to it.

[US-5.2 Recording](https://github.com/das-bhaskar/Conco-ordinates/blob/main/e2e-video-recordings/2026-04-05_PR-local/us_5_2.mp4)


### Note

One of the requirements of this project was to implement automated E2E Tests. Epic 1, 2 and 5 tests were successfully implemented. Unfortunately, epic 3 tests could not be implemented as automated E2E tests due to the google calendar api verification step making the tests crash in the workflow. Furthermore, for unknown reasons, epic 4 tests could not be implemented as automated tests. After multiple tries changing the parameters of the emulator, the api-level of the emulator, the type of emulator, etc the tests would not pass in the workflow. On the other hand, all tests were successfully running locally when running on personal emulators. 