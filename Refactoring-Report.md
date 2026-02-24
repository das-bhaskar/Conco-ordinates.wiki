# Sprint 3 Refactoring Report

[cite_start]As part of our architectural evolution, we moved from a "God Activity" model to a reactive MVVM (Model-View-ViewModel) architecture[cite: 5, 6]. [cite_start]This refactor focused on decoupling geography from the UI and ensuring the project remains testable and scalable[cite: 27, 28].

## Refactoring Activity Table

| Refactoring Type | Commit Link & Modified Lines | Reason for Refactoring |
| :--- | :--- | :--- |
| **Move Method** | [Link to MapsActivity] | [cite_start]Transferred coordinate math and building detection logic from the Activity to `MapViewModel` and `CampusRepo` to resolve the "bloated" Activity issue[cite: 5, 21]. |
| **Extract Class** | [Link to MapViewModel] | [cite_start]Created the ViewModel to act as a lifecycle-aware "command center," protecting calculations from resets during screen rotations[cite: 63, 64]. |
| **Replace Data Value with Object** | [Link to campuses.json] | [cite_start]Swapped hard-coded points for a centralized Polygon-based JSON system, allowing building shapes to be managed without touching Kotlin code[cite: 31, 39]. |
| **Separate Domain from Presentation** | [Link to CampusMap.kt] | [cite_start]Replaced imperative XML layouts with Declarative Jetpack Compose, ensuring the UI has zero logic and only reflects the ViewModel state[cite: 5, 13, 94]. |
| **Introduce Repository** | [Link to CampusData.kt] | [cite_start]Implemented a Singleton repository to act as a gatekeeper for data, ensuring JSON parsing happens only once to save memory[cite: 41, 42]. |
| **Encapsulate Field** | [Link to MapViewModel.kt] | [cite_start]Made state "setters" private to ensure only the ViewModel can modify data, preventing accidental bugs from UI components[cite: 70, 71]. |

## Key Refactoring Rationales

### 1. The "Brain" (ViewModel) vs. The "Mirror" (View)
We established a strict **Single Source of Truth**. [cite_start]UI components like the `CampusToggle` and `CampusMap` are now "stateless"—they receive data via parameters and send actions back via callbacks[cite: 7, 104, 113]. [cite_start]This makes the UI bind directly to the data, removing "lag" and manual refresh triggers[cite: 5, 120].

### 2. Strategic Buffers & Optimization
* [cite_start]**15-Meter Buffer:** We implemented `isLocationOnPath` with a 15-meter tolerance to handle "GPS Jitter," preventing buildings from flickering between Maroon and Gold when a user is near a wall[cite: 24, 25, 75].
* [cite_start]**Optimization Shield:** A movement threshold of 0.00002 coordinates was added to prevent the app from running complex math if the user is stationary, protecting battery life[cite: 86, 171, 172].

### 3. Maintenance "Off-Limits" Philosophy
[cite_start]To prevent the code from sliding back into a "spaghetti" mess, we have adopted these strict rules[cite: 5]:
* [cite_start]**No UI in Logic:** `MapViewModel` and `CampusRepo` must remain "pure" Kotlin; if it cannot run as a unit test without a phone, it doesn't belong there[cite: 174, 175].
* [cite_start]**No Logic in Composables:** Any calculation for coordinates or distances found in a UI file must be moved to the ViewModel[cite: 111, 112].
* [cite_start]**No Context in ViewModel:** We avoid passing Activity or App context into the ViewModel to prevent memory leaks[cite: 176, 177].