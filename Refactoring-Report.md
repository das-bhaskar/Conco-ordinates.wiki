# Sprint 3 – Refactoring Report

## Refactoring Overview

During this sprint, we performed structural refactoring to improve architecture, readability, maintainability, and testability.

### Objectives

- Eliminate the "God Activity"
- Separate UI, logic, and data layers
- Improve lifecycle safety
- Improve scalability
- Increase unit testability


---

# Refactorings Performed



## 1. Extract Class

**Refactoring Type:** Extract Class  
**Catalog Reference:** https://refactoring.guru/extract-class  

**Commit:**  
`[Refactoring] Extract MapViewModel from MapsActivity`  
https://github.com/das-bhaskar/Conco-ordinates/commit/<commit-hash>

### Description

Business logic was extracted from `MapsActivity.kt` into `MapViewModel.kt`, including:

- Building detection logic  
- Campus state management  
- Highlight logic  
- Navigation state handling  

### Reason

`MapsActivity` previously handled:

- UI rendering
- GPS updates
- Campus detection
- Business logic

This violated the Single Responsibility Principle and created a large, tightly coupled class.

By extracting a ViewModel:

- Responsibilities are separated
- Logic is lifecycle-safe
- Code is easier to test
- Architecture is cleaner

---

## 2. Move Method

**Refactoring Type:** Move Method  
**Catalog Reference:** https://refactoring.guru/move-method  

**Commit:**  
`[Refactoring] Move campus detection logic to CampusRepo`  
https://github.com/das-bhaskar/Conco-ordinates/commit/<commit-hash>

### Description

Methods such as:

- `getCampus(LatLng)`
- Polygon detection logic
- Proximity calculations  

were moved from `MapsActivity` to `CampusRepo.kt`.

### Reason

Geographical and data logic belongs to the data layer, not the UI layer.

Benefits:

- Centralized campus logic
- Improved reusability
- Reduced duplication
- Easier future campus additions

---

## 3. Replace Large Class (Introduce MVVM)

**Refactoring Type:** Replace Large Class  
**Catalog Reference:** https://refactoring.guru/smells/large-class  

**Commit:**  
`[Refactoring] Introduce MVVM architecture`  
https://github.com/das-bhaskar/Conco-ordinates/commit/<commit-hash>

### Description

The project was reorganized into:

- `data/`
- `viewmodel/`
- `ui/`

### Reason

Previously, responsibilities were mixed:

- Data parsing
- UI rendering
- State management
- Location handling

The MVVM structure:

- Separates concerns
- Improves maintainability
- Supports scalability
- Enables better testing

---

## 4. Replace Implementation (XML → Jetpack Compose)

**Refactoring Type:** Replace Implementation  

**Commit:**  
`[Refactoring] Migrate XML UI to Jetpack Compose`  
https://github.com/das-bhaskar/Conco-ordinates/commit/<commit-hash>

### Description

- Removed `activity_maps.xml`
- Introduced Compose-based UI components
- Converted imperative UI updates to reactive state-based UI

### Reason

The XML-based UI required:

- Manual view lookups
- Manual state updates
- More boilerplate code

Jetpack Compose provides:

- Reactive UI updates
- Cleaner state handling
- Less boilerplate
- Better scalability

---

## 5. Introduce Repository

**Refactoring Type:** Introduce Repository  

**Commit:**  
`[Refactoring] Introduce CampusRepo`  
https://github.com/das-bhaskar/Conco-ordinates/commit/<commit-hash>

### Description

Created `CampusRepo.kt` to:

- Centralize campus data
- Handle JSON parsing
- Provide campus lookup logic

### Reason

Previously:

- Data logic was scattered
- JSON parsing occurred in UI logic

Now:

- Data is centralized
- Parsing happens once
- Memory usage is optimized
- New campuses can be added easily

---

## 6. Encapsulate Field

**Refactoring Type:** Encapsulate Field  
**Catalog Reference:** https://refactoring.guru/encapsulate-field  

**Commit:**  
`[Refactoring] Encapsulate ViewModel state`  
https://github.com/das-bhaskar/Conco-ordinates/commit/<commit-hash>

### Description

Changed mutable state from:

```kotlin
var currentCampus = ...

to

private var _currentCampus = mutableStateOf(...)
val currentCampus: State<Campus> get() = _currentCampus