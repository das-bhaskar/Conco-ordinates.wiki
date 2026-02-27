printf "> ⚠️ This page has been reorganized.\n>\n> Please start here: [[Sprint 3–4 – Testing Report]]\n>\n> Related pages:\n> - [[Sprint 5–6 – E2E Tests]]\n> - [[Usability Testing Report]]\n\n---\n\n" | cat - Testing-Plan-and-Report.md > temp && mv temp Testing-Plan-and-Report.md

# 6. Testing Plan and Report

---

## 6.1 Unit Testing

**How we conduct unit testing:**  
- **Tools:**  
  - **JUnit**: Core framework for unit testing Kotlin/Java code.  
  - **Mockito-Kotlin**: To mock objects like `GoogleMap` and simulate behavior.  
- **Relevant Units:**  
  - `CampusData.kt`: building coordinates & campus geofences.  
  - Core logic: building detection, point-in-polygon checks, proximity calculations.  
- **Units not covered by unit tests:**  
  - `MapsActivity` & `MainActivity` → depend on Android OS lifecycle and UI thread.  
  - **GoogleMap SDK** objects → need emulator/device.  
  - **Alternative:** manual integration testing and end-to-end testing.  

---

## 6.2 Test Code Coverage

**Coverage Overview (on release day):**  
- **Total coverage:** 89% (above 80% target)  
- **Statement/Line coverage:** 89%  
- **Branch coverage:** 78%  
- **Method/Function coverage:** 85%  



**Notes:**  
- Core logic & data fully covered.  
- UI, Android lifecycle components, and Google Maps SDK are excluded.

---

## 6.3 Acceptance Testing

- **Process:**  
  - Each acceptance test is mentioned in the user story.  
  - Issue contains clear **acceptance criteria**.  


---

## 6.4 System / End-to-End (E2E) Testing

**Purpose:** Test full features by interacting with the system.  

- **Tools:**  
- **JUnit + Mockito:** For supporting mock data where necessary.  

- **Example E2E Steps for a User Story:**  
1. Open the app → navigate to campus map.  
2. Switch campuses using the toggle button.  
3. Tap a building to view pop-up info.  
4. Verify map updates and correct building info is displayed.  

- **Recording:**  
- E2E tests are recorded as video/GIF for verification.  
- Links to recordings: https://github.com/user-attachments/assets/a93bcef2-3532-4739-ba8b-f239096e5b72

---





## 6.5 Usability Testing

---

## Summary

- **Unit Testing:** JUnit + Mockito, 3 tests, core logic & data verified  
- **Code Coverage:** 89% total, branch 78%, function 85%, UI & lifecycle tested manually  
- **Acceptance Testing:** Clear acceptance criteria mentioned in user stories 
- **End-to-End Tests:** Full workflows tested and recorded  

