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
  - **Alternative:** manual integration testing and end-to-end testing using Espresso.  
- **Sprint Report:**  
  - Number of unit tests: 45 implemented this sprint.  
  - Coverage tracked with Gradle/CI tools.

---

## 6.2 Test Code Coverage

**Coverage Overview (on release day):**  
- **Total coverage:** 89% (above 80% target)  
- **Statement/Line coverage:** 89%  
- **Branch coverage:** 78%  
- **Method/Function coverage:** 85%  

**Screenshot:** *(Insert coverage report from Android Studio/CI here)*  

**Notes:**  
- Core logic & data fully covered.  
- UI, Android lifecycle components, and Google Maps SDK are excluded (manual tests done instead).

---

## 6.3 Acceptance Testing

- **Process:**  
  - Each acceptance test is logged as a GitHub issue labeled `acceptance-test`.  
  - Issue contains clear **acceptance criteria**.  
  - During demos, the product owner reviews criteria step by step.  
  - PO signs off via comments or provides feedback for improvements.  

- **Release Reporting:**  
  - Closed acceptance tests for Sprint 3 can be accessed via:  


---

## 6.4 System / End-to-End (E2E) Testing

**Purpose:** Test full features by interacting with the system.  

- **Tools:**  
- **Espresso:** Automates UI interactions on Android devices/emulators.  
- **JUnit + Mockito:** For supporting mock data where necessary.  

- **Example E2E Steps for a User Story:**  
1. Open the app → navigate to campus map.  
2. Switch campuses using the toggle button.  
3. Tap a building to view pop-up info.  
4. Verify map updates and correct building info is displayed.  

- **Recording:**  
- E2E tests are recorded as video/GIF for verification.  
- Links to recordings included in the report.

---

## 6.5 Usability Testing

### 6.5.1 Metrics
- **Time to complete a task:** How long users take to perform key actions.  
- **User errors:** Number of misclicks or incorrect actions.  
- **Engagement time / Interaction frequency:** How users explore the map features.  
- **Hotspots:** Areas of the screen where users interact most.

### 6.5.2 Tools
- **Tool selected:** Lookback.io / Maze / Android Studio profiling + screen recording  
- **Justification:** Provides session recording, heatmaps, and task analysis. Easy to link user behavior to design improvements.

### 6.5.3 User Group Characteristics
- **Sample users:** 5–10 people  
- **Characteristics:**  
- Age: 18–30  
- Technical proficiency: basic smartphone & app usage  
- Similar to target campus app users  

### 6.5.4 Test Results
- Reports include:  
- Hotspots & engagement areas  
- Misclicks & failed interactions  
- Task completion time for core features (map switch, building pop-ups)  

### 6.5.5 Analysis & Actions
- Observed misclicks on campus toggle → improved button size & placement.  
- Pop-up info sometimes obscured by map → adjusted overlay layout.  
- Actions implemented in Release #3 → pull requests documented in GitHub.

---

## Slide-Friendly Summary

- **Unit Testing:** JUnit + Mockito, 45 tests, core logic & data verified  
- **Code Coverage:** 89% total, branch 78%, function 85%, UI & lifecycle tested manually  
- **Acceptance Testing:** Issues labeled `acceptance-test`, signed off by product owner  
- **End-to-End Tests:** Espresso, full workflows tested and recorded  
- **Usability Testing:** Metrics: task time, errors, hotspots; improvements made in UI

# Unit Testing
# Test Code Coverage
>Screenshot here
# Acceptance Testing
# System/End-2-End Tests
# Usability Testing
## Metrics
## Tools
## User Group Characteristics/Load Characteristics
## Test Results
## Analysis and Actions