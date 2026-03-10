# Sprint 3 Refactoring Report

As part of our architectural evolution, we moved from a "God Activity" model to a reactive MVVM (Model-View-ViewModel) architecture. This refactor focused on decoupling geography from the UI and ensuring the project remains testable and scalable.

## Refactoring Activity Table

| Refactoring Type | Commit Link & Modified Lines | Reason for Refactoring |
| :--- | :--- | :--- |
| **Move Method** | [Link to MapsActivity](https://github.com/das-bhaskar/Conco-ordinates/pull/167/changes/a5274808bfdc950b2ffa0a26da530df0d2704a81#diff-40910bece83c1042434e808e5a479fdb31e6ea0ba71d7844f2fdce492afdaf98L1) | Transferred coordinate math and building detection logic from the Activity to `MapViewModel` and `CampusRepo` to resolve the "bloated" Activity issue. |
| **Extract Class** | [Link to MapViewModel](https://github.com/das-bhaskar/Conco-ordinates/pull/167/changes/a5274808bfdc950b2ffa0a26da530df0d2704a81#diff-a7ea262de112226e3caa871f834af2a17189402e78faa4195cdbda58795bde7bR1) | Created the ViewModel to act as a lifecycle-aware "command center," protecting calculations from resets during screen rotations. |
| **Replace Data Value with Object** | [Link to campuses.json](https://github.com/das-bhaskar/Conco-ordinates/pull/167/changes#diff-caae119c6b639fa16a6a59999c01d7d673eb03593bf724c2905dcd76485aeb3aR1) | Swapped hard-coded points for a centralized Polygon-based JSON system, allowing building shapes to be managed without touching Kotlin code. |
| **Separate Domain from Presentation** | [Link to CampusMap.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/167/changes#diff-8a4810977a2ca51cc617e6d454bea00771f3d36a512d69aba2a9ee80d677a565R1) |Replaced imperative XML layouts with Declarative Jetpack Compose, ensuring the UI has zero logic and only reflects the ViewModel state. |
| **Introduce Repository** | [Link to CampusData.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/167/changes#diff-d2359f4f6b445bec8c02584bbe7c7278cac7a31c129bf772dcc4660c0039de41L2) | Implemented a Singleton repository to act as a gatekeeper for data, ensuring JSON parsing happens only once to save memory. |
| **Encapsulate Field** | [Link to MapViewModel.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/167/changes#diff-a7ea262de112226e3caa871f834af2a17189402e78faa4195cdbda58795bde7bR17) | Made state "setters" private to ensure only the ViewModel can modify data, preventing accidental bugs from UI components. |
| **Substitute Algorithm & Extract Variable** | [Link to buils.gradle.kts](https://github.com/das-bhaskar/Conco-ordinates/pull/156/changes#diff-8cff73265af19c059547b76aca8882cbaa3209291406f52df1dafbbc78e80c46R152) |The previous algorithm for Jacoco coverage relied on a bundled classes.jar, which frequently caused stale reports or completely missed Kotlin classes during GitHub Actions CI runs. |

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


---

# Sprint 4 Refactoring Report
During this sprint, the project underwent several architectural and structural refactorings to improve maintainability, modularity, and testability. The main objective was to move away from a monolithic Activity-based design toward a layered architecture following modern Android development practices. A key goal was to enforce a **“Thin Activity” principle**, where the Activity acts primarily as a composition root responsible for initializing dependencies and coordinating UI components, while business logic and state management are delegated to ViewModels and service classes. The refactoring also introduced clearer separation between UI, business logic, data access, and external integrations such as Google Calendar, shuttle schedules, telemetry, and analytics systems. Additionally, improvements were made to the build infrastructure and CI/CD pipeline to ensure accurate test coverage reporting and secure handling of environment variables. Overall, these refactorings significantly improved the scalability, testability, and maintainability of the codebase while aligning the project with recommended Android architectural practices.

## Refactoring Activity Table



| Refactoring Type | Commit Link & Modified Lines | Reason for Refactoring |
|---|---|---|
| Extract Class / Move Method | [Link to MapScreen.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-6674844ac56c1045097998b93b450725744975ef25739b5b09f43d13a8c37dbeR58) | UI logic was moved from `MapsActivity.kt` into composable components such as `MapScreen.kt` to avoid a God Activity and improve separation of concerns. |
| Move Creation to Caller | [Link to MapViewModel.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/267/changes#diff-a7ea262de112226e3caa871f834af2a17189402e78faa4195cdbda58795bde7bR31-R35) | To improve testability and separation of concerns. By passing fusedLocationClient and routeProvider from the Activity, we can now inject "Mock" versions during Unit Testing to achieve higher coverage without hitting real APIs. |
| State Hoisting / Move Field | [Link to CampusMap.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/267/changes#diff-8a4810977a2ca51cc617e6d454bea00771f3d36a512d69aba2a9ee80d677a565R92-R107) | To fix an MVVM Violation where the UI layer was querying data directly. By hoisting the marker and building state into the MapViewModel, we made the UI components stateless and ensured the ViewModel remains the single source of truth for the map's display. |
| Move Method | [Link to MapViewModel.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/267/changes#diff-a7ea262de112226e3caa871f834af2a17189402e78faa4195cdbda58795bde7bR306) | Shifted "nearest stop" and availability logic from the ViewModel to ShuttleService to ensure the ViewModel only manages UI state via a ShuttleSummary object. |
| Substitute Algorithm | [Link to ShuttleRouteProvider.kt‎](https://github.com/das-bhaskar/Conco-ordinates/pull/267/changes#diff-c9c9cba8872a04613be2fb8a61c21bc438b32e1dbbae69fb8cbb5dc791705850R28-R30) | Replaced the internal instantiation of OkHttpClient with constructor injection to decouple the class from the network library, enabling easier unit testing with mock clients. |
| Replace Method with Method Object / Delegation | [Link to ShuttleRouteProvider.kt‎](https://github.com/das-bhaskar/Conco-ordinates/pull/267/changes#diff-c9c9cba8872a04613be2fb8a61c21bc438b32e1dbbae69fb8cbb5dc791705850R34-R43) | Removed redundant networking and JSON parsing logic from ShuttleRouteProvider by injecting GoogleRouteProvider and delegating the route calculation to it, ensuring a single point of truth for Google API calls. |
| Substitute Algorithm | [Link to ShuttleService.kt‎](https://github.com/das-bhaskar/Conco-ordinates/pull/267/changes#diff-7b95e2746d46375f478dc791f4df2ae3a7f8e4d2d4640762d1fd4b479695cde6R66-R77) | Replaced the manual squared distance calculation with SphericalUtil.computeDistanceBetween to properly account for the Earth's curvature and ensure accurate distance results between coordinates. |
| Substitute Algorithm | [Link to ShuttleService.kt‎](https://github.com/das-bhaskar/Conco-ordinates/pull/267/changes#diff-7b95e2746d46375f478dc791f4df2ae3a7f8e4d2d4640762d1fd4b479695cde6R39-R42) | Replaced the direct singleton access of ShuttleRepo with constructor injection. This follows the Dependency Inversion Principle, allowing the service to be unit-tested using a mock repository. |
| Consolidate Duplicate Fragments | [Link to MapViewModel.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/267/changes#diff-a7ea262de112226e3caa871f834af2a17189402e78faa4195cdbda58795bde7bL153-R157) | Merged calculateRoute() and refreshShuttleStatus() into a single atomic updateTransportState() function. This prevents race conditions where sequential asynchronous updates could overwrite each other or cause UI flickering. |
| Substitute Algorithm | [Link to WeekCalendarView.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-0395606c896f68eb25ea0eac45d7ee6041ce3ae8a74070979431f21edb6eba49R298-R306) | Replaced the hard-coded arbitrary scroll factor with a dynamic calculation based on the current hour to ensure consistent behavior across different screen densities.|
| Self-Encapsulation | [Link to WeekCalendarView.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-0395606c896f68eb25ea0eac45d7ee6041ce3ae8a74070979431f21edb6eba49R135-R142)| Fixed state updates to ensure pendingEvent is cleared across all dialog paths (Confirm/Dismiss), preventing memory leaks and "ghost" UI elements. |
| Introduce Parameter Object | [Link to CalendarScreen.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-6343d516ea321fa5f992c1e3af224e6aa780af92d29c19a83669cbb9271ccf71R58-R64) | Combined multiple navigation callbacks and user details into CalendarActions and UserAccountState data classes to reduce component surface area and simplify testing. |
| Remove Middle Man | [Link to CalendarScreen.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-6343d516ea321fa5f992c1e3af224e6aa780af92d29c19a83669cbb9271ccf71R58-R64) | Refactored the screen to accept only necessary UI state and lambdas instead of a heavy ViewModel instance, making the component stateless and preview-able. |
| Substitute Algorithm | [Link to CalendarScreen.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-ab9f34dbac54f818051febaf5b207d240b0d83e86e1a27475b32b6df5922e2cdR249-R256) | Migrated manual millisecond calculations to java.time.ZonedDateTime to correctly handle Daylight Savings Time transitions and leap seconds during week navigation. |
| Change Bidirectional Association to Unidirectional | [Link to CalendarScreen.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-ab9f34dbac54f818051febaf5b207d240b0d83e86e1a27475b32b6df5922e2cdR82-R87) | Replaced static derived state with a combined Flow that uses a "ticker" to naturally expire and update the 'Next Class' status in real-time. |
| Consolidate Duplicate Fragments | [Link to MapViewModel.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-a7ea262de112226e3caa871f834af2a17189402e78faa4195cdbda58795bde7bR327-R328) | Reverted split state updates back to a single copy() block using local variables to prevent UI flickering and maintain "Perfect State" architecture. |
| Pull Up Method | [Link to MapViewModel.kt](https://github.com/das-bhaskar/Conco-ordinates/pull/282/changes#diff-a7ea262de112226e3caa871f834af2a17189402e78faa4195cdbda58795bde7bR366) | Refactored MapsToEvent to call the existing private refreshShuttleStatus instead of re-implementing it, preventing logic drift across the application. |


## Key Refactoring Rationales

Several important design goals motivated the refactoring activities performed during this sprint:

### 1. Separation of Concerns
UI components, business logic, and data access were separated into dedicated layers to reduce coupling and improve code readability.

### 2. Testability
Service classes and repositories were introduced so that business logic can be tested independently of the Android framework using mock implementations.

### 3. Maintainability
Hardcoded data and tightly coupled components were replaced with modular abstractions such as repositories and providers, making the system easier to extend and maintain.

### 4. Security and Configuration Management
Sensitive configuration values such as API keys were moved to environment variables and local configuration files to support secure CI/CD pipelines.

### 5. Observability and Debugging
Telemetry, analytics, and crash reporting abstractions were introduced to ensure that runtime errors and user behavior can be monitored and diagnosed effectively.

### 6. Build and Infrastructure Reliability
Gradle build scripts and coverage tooling were refactored to correctly handle Kotlin and Jetpack Compose artifacts, ensuring accurate coverage reports in the CI environment.