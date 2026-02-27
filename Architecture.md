
# Overview
>Describe the architectural style adopted and justify.
# Domain Model
<img width="2301" height="850" alt="Domain-Model" src="https://github.com/user-attachments/assets/c7fbe9ae-ab4c-44c0-8630-ee6e16fdba86" />

# Component Diagram
<img width="1257" height="647" alt="image" src="https://github.com/user-attachments/assets/69e629d3-d00a-470c-8750-510b3598e4a3" />

# ER Diagram
>Example Below
<img width="360" height="137" alt="image" src="https://github.com/user-attachments/assets/76898942-a56f-41a0-8d31-7212e8582c81" />

# Class Diagram

To follow the object-oriented design principle of *depending on abstractions*, the class diagram is split into sub-diagrams based on packages/components.  
Each layer depends on interfaces, enabling extension with minimal coupling.

### Sub-Diagram A — Domain + Routing Model
<img width="751" height="531" alt="Screenshot 2026-02-24 at 8 46 46 PM" src="https://github.com/user-attachments/assets/4a6e190f-b843-4d3f-aeef-3e67f9fe1aa9" />

### Sub-Diagram B — Application Services (Abstraction-driven)

<img width="1321" height="220" alt="Screenshot 2026-02-24 at 8 59 10 PM" src="https://github.com/user-attachments/assets/4e7bd53b-e00d-44bd-898e-f3b1e2099585" />

### Sub-Diagram C — Infrastructure (Repositories + Providers) Implements Abstractions

Because the infrastructure layer contains many elements, we present it as two focused sub-diagrams:
<img width="1324" height="131" alt="Screenshot 2026-02-24 at 9 15 39 PM" src="https://github.com/user-attachments/assets/e8eb5bc1-1c21-4ab4-9a13-29deac8921c7" />

<img width="1323" height="209" alt="Screenshot 2026-02-24 at 9 20 54 PM" src="https://github.com/user-attachments/assets/aeb4a052-9107-4567-b6f8-814c27cac0e5" />


- **C1:** Repository implementations and how they implement service abstractions.
- **C2:** External integrations/providers hidden behind interfaces to reduce coupling and support extension.


# Design Patterns
## Strategy Design Pattern

### Description
The Strategy design pattern is a behavioral design pattern that defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime. Instead of implementing multiple conditional statements within a single class, the Strategy pattern delegates the algorithmic behavior to separate strategy classes that share a common interface.

This pattern allows the system to select or switch between different behaviors dynamically without modifying the client code. Each strategy implements the same interface but provides a different implementation of the algorithm.

---

### Justification for Use in This Project
The Strategy pattern is well-suited for this project because the system must support multiple variations of behavior that may change over time or depend on user preferences, system configuration, or accessibility needs.

Using the Strategy pattern provides the following benefits:

- **Improved maintainability:** New behaviors can be added without modifying existing code, reducing the risk of introducing bugs.
- **Open/Closed Principle compliance:** The system is open for extension but closed for modification.
- **Reduced conditional logic:** Replaces large `if-else` or `switch` statements with clean, modular strategy implementations.
- **Runtime flexibility:** Allows the system to select or change behavior dynamically at runtime.
- **Better testability:** Each strategy can be tested independently.

---

### Application in the Project
In this project, the Strategy pattern can be applied in scenarios such as:

- Different data processing or validation rules depending on user roles
- Multiple notification delivery methods (e.g., visual, text-based, accessible formats)
- Alternative UI interaction strategies for accessibility (keyboard navigation vs mouse interaction)
- Different sorting, filtering, or recommendation behaviors

By encapsulating these behaviors as separate strategies, the system remains flexible, scalable, and easier to evolve as requirements change.

---

### Impact on Accessibility
The Strategy pattern supports accessibility by allowing the system to provide different interaction or presentation strategies for users with different needs. For example, the application can dynamically select an accessible interaction strategy for users relying on keyboard navigation or screen readers, without changing the core system logic.

---

### Conclusion
The Strategy design pattern enhances the modularity and extensibility of the system while supporting future growth and accessibility requirements. Its use in this project aligns with best practices in object-oriented design and contributes to a clean and maintainable architecture.

# External Libraries and Frameworks

This section documents the external libraries and frameworks that were assessed and/or selected to implement the Conco-ordinates system. Each technology is assessed for architectural fit, scalability, learning curve, performance, and accessibility support.
---

## Frontend / Mobile Platform

### Android SDK (Jetpack)

**Expected Role in the System Architecture:**
The primary mobile platform and framework for the mobile (Presentation Layer) client, including UI, navigation flows, background processing, etc.

**Key Capabilities for This Project:**

* Interactive maps and navigation UI
* Navigation of UI from search to directions to favorites
* Integration of outdoor routing via Google Maps APIs
* Background processing support (location updates, caching)

**Advantages:**

* Supported by Google with an expectation of longevity
* Jetpack components (Navigation, View Model, Room, WorkManager) encourage/force good architectural separation
* Superior speed and extensive integration with Android tools and APIs
* Excellent documentation

**Disadvantages:**

* Some components are new and introduce a learning curve (e.g., Jetpack Compose)
* Android-specific solution does not allow for rapid cross-platform use
* Need to manage lifecycles carefully to avoid memory issues and inconsistencies

**Accessibility Considerations:**

* Native support for TalkBack (screen readers) and correct semantic UI component roles
* Native tools to assess UI contrast, touch targets, and keyboard focus order
* Accessibility-friendly navigation patterns for keyboard and assistive devices

---

### Unity

**Role in the System Architecture:**

Potentially the mobile platform used for 3D indoor navigation.

**Relevant Features for This Use Case:**

* 3D building rendering capabilities
* Cross-platform capabilities (e.g., Android, iPhone, desktop)
* Supports AR/VR navigation features in the future

**Advantages:**

* Extensive immersive rendering features
* Well-suited for future AR/VR mobile systems
* Cross-platform system development capabilities

**Disadvantages:**

* Overkill for a campus navigation aid application
* Adds significant complexity and performance demand to the mobile platform
* Lengthens development time considerably
* Does not apply existing mobile UI accessibility support solutions

Accessibility Considerations:

* Limited screen reader support; plugins are needed for basic functionality
* Requires significant custom coding to facilitate screen reader accessibility

**Determination:**

The program was assessed but was rejected due to scope, emphasis on accessibility, and development time constraints.

---

## Backend / Networking

### Retrofit (An Android Networking Library)

Expected Role in the System Architecture:
The library that handles networking for the mobile (Application Layer) client, interfacing with backend REST APIs.

**Relevant Features for This Use Case:**

* Client communication with backend services and third-party map services
* Typed requests/responses to minimize data transfer errors
* Integration of various HTTP endpoint(s)

**Advantages:**

* Easy-to-use abstraction of HTTP requests/responses
* Reduces the repetitive processes of setting up networking code
* Integrates seamlessly with JSON serializers and other Android arch components
* Makes maintainable API access code

## Disadvantages:

* Network operation only; other capabilities must rely on other libraries (e.g., caching, retries)
* Error handling should be purposeful to improve user experience

**Accessibility Considerations:**
* None directly; however, a well-defined API facilitates meaningful error handling displays to users in the UI

---

## Documentation, Design & Collaboration Tools

### Draw.io

**Role in the Architecture Process:**
Tool used to create domain models, component diagrams, ER diagrams, etc.

**Advantages:**

* Free to use
* Can be quickly iterated upon
* Cloud-based; a great collaboration tool for teams
* Easy exportation into reports

**Disadvantages:**

* No automatic synchronization with codebase  
* Diagrams must be manually maintained as the system evolves

---

### Figma

**Role in the Design Process:**

Used for sketching initial mockups and interaction workflows for usability testing

**Advantages:**

* Enables real-time collaboration amongst multiple stakeholders
* Usability testing with actual users improves design accuracy
* Helps finalize previously agreed-upon UI components
* Allows early identification of UI component consistency issues

**Disadvantages:**

* Advanced collaboration features require fund allocation
* Not directly linked to any artifact being implemented

**Accessibility Considerations:**

* Contains built-in contrast checking; tooling for detecting design flaws (e.g., consistent viewport dimension distribution, etc.)
* Can identify potential accessibility flaws before coding begins

## Summary and Architectural Fit

The tools fit into the multi-tiered architecture of the implementation of this system, layered application-client architecture. Android Jetpack offers an excellent mobile application base that assures accessibility and maintainability, while Retrofit provides maintainable REST API access code. Figma and Draw.io encourage disciplined use of a design/architecture documentation process, making sure artifacts are iterated on correctly.

The assessment processes ensured proper architectural fit, development speed considerations, accessibility-supportive features, and manageable maintenance needs, all ensuring that this technology would fit the current needs of the project while being extendable and scalable.


> ⚠️ This page has been reorganized.
>
> Please start here: [[Architecture Overview]]
>
> Related pages:
> - [[Domain Model]]
> - [[Component Diagram]]
> - [[ER Diagram]]
> - [[Class Diagram]]
> - [[Design Patterns]]
> - [[External Libraries & Frameworks]]