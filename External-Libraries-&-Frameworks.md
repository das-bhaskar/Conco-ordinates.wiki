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