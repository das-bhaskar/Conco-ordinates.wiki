# Sprint 3 Refactoring Report

As part of our architectural evolution, we moved from a "God Activity" model to a reactive MVVM (Model-View-ViewModel) architecture. This refactor focused on decoupling geography from the UI and ensuring the project remains testable and scalable.

## Refactoring Activity Table

| Refactoring Type | Commit Link & Modified Lines | Reason for Refactoring |
| :--- | :--- | :--- |
| **Move Method** | [a5274808bfdc950b2ffa0a26da530df0d2704a81] | Transferred coordinate math and building detection logic from the Activity to `MapViewModel` and `CampusRepo` to resolve the "bloated" Activity issue. |
| **Extract Class** | [Link to MapViewModel] | Created the ViewModel to act as a lifecycle-aware "command center," protecting calculations from resets during screen rotations. |
| **Replace Data Value with Object** | [Link to campuses.json] | Swapped hard-coded points for a centralized Polygon-based JSON system, allowing building shapes to be managed without touching Kotlin code. |
| **Separate Domain from Presentation** | [Link to CampusMap.kt] |Replaced imperative XML layouts with Declarative Jetpack Compose, ensuring the UI has zero logic and only reflects the ViewModel state. |
| **Introduce Repository** | [Link to CampusData.kt] | Implemented a Singleton repository to act as a gatekeeper for data, ensuring JSON parsing happens only once to save memory. |
| **Encapsulate Field** | [Link to MapViewModel.kt] | Made state "setters" private to ensure only the ViewModel can modify data, preventing accidental bugs from UI components. |

## Key Refactoring Rationales

### 1. The "Brain" (ViewModel) vs. The "Mirror" (View)
We established a strict **Single Source of Truth**. UI components like the `CampusToggle` and `CampusMap` are now "stateless"—they receive data via parameters and send actions back via callbacks. This makes the UI bind directly to the data, removing "lag" and manual refresh triggers.

### 2. Strategic Buffers & Optimization
* **15-Meter Buffer:** We implemented `isLocationOnPath` with a 15-meter tolerance to handle "GPS Jitter," preventing buildings from flickering between Maroon and Gold when a user is near a wall.
* **Optimization Shield:** A movement threshold of 0.00002 coordinates was added to prevent the app from running complex math if the user is stationary, protecting battery life.

### 3. Maintenance "Off-Limits" Philosophy
To prevent the code from sliding back into a "spaghetti" mess, we have adopted these strict rules:
* **No UI in Logic:** `MapViewModel` and `CampusRepo` must remain "pure" Kotlin; if it cannot run as a unit test without a phone, it doesn't belong there.
* **No Logic in Composables:** Any calculation for coordinates or distances found in a UI file must be moved to the ViewModel.
* **No Context in ViewModel:** We avoid passing Activity or App context into the ViewModel to prevent memory leaks.