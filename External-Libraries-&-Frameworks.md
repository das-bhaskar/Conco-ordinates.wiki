# External Libraries and Frameworks

---

## Programming Language

### Kotlin

**Role in the System Architecture:**

Kotlin is the primary programming language used to develop the Android mobile application. It is used across the presentation, application, and data layers of the system architecture.

**Relevant Features for This Use Case:**

* Modern and concise syntax
* Null safety to reduce runtime errors
* Full interoperability with Java libraries
* Officially supported by Google for Android development

**Advantages:**

* Reduces boilerplate code compared to Java
* Strong type system and null safety improve reliability
* Well supported by Android Studio and the Android ecosystem
* Improves developer productivity and maintainability

**Disadvantages:**

* Learning curve for developers unfamiliar with Kotlin
* Some older libraries are still primarily designed for Java

---

## Frontend / Mobile Platform

### Android SDK with Jetpack Compose

**Expected Role in the System Architecture:**

The Android SDK provides the core framework used to build the mobile application. Jetpack Compose is used as the declarative UI framework responsible for implementing the Presentation Layer of the system.

**Key Capabilities for This Project:**

* Declarative UI development using Jetpack Compose
* Navigation between screens (search, directions, favorites)
* Integration with Google Maps APIs for outdoor navigation
* Background processing support for location updates and caching

**Advantages:**

* Official Android framework supported by Google
* Jetpack components encourage modular architecture
* Simplifies UI development through declarative design
* Excellent documentation and tooling within Android Studio

**Disadvantages:**

* Jetpack Compose introduces a learning curve for developers
* Android-specific solution does not support rapid cross-platform deployment
* Requires careful lifecycle management to avoid state inconsistencies

**Accessibility Considerations:**

* Native support for TalkBack screen readers
* Built-in accessibility guidelines for touch targets and contrast
* Supports semantic UI roles to assist assistive technologies

---

### Unity (Evaluated but Not Selected)

**Role in the System Architecture:**

Unity was evaluated as a potential platform for implementing 3D indoor navigation features.

**Relevant Features for This Use Case:**

* 3D environment rendering
* Cross-platform deployment capabilities
* Potential for AR/VR navigation features

**Advantages:**

* Powerful rendering capabilities
* Strong support for immersive visual environments
* Cross-platform application development

**Disadvantages:**

* Provides capabilities beyond the scope of the current project
* Introduces additional development complexity
* Higher performance requirements for mobile devices
* Limited native accessibility support

**Accessibility Considerations:**

* Limited support for screen readers
* Requires custom implementation for accessibility features

**Determination:**

Unity was evaluated but ultimately rejected due to scope limitations, accessibility concerns, and increased development complexity.

---

## Backend / Networking

### Retrofit (Android Networking Library)

**Expected Role in the System Architecture:**

Retrofit is used to handle networking communication between the mobile application and backend REST APIs. It enables structured and maintainable API integration within the Application Layer.

**Relevant Features for This Use Case:**

* Communication with backend services and third-party APIs
* Typed HTTP requests and responses
* Integration with JSON serializers such as Gson or Moshi

**Advantages:**

* Simplifies HTTP networking implementation
* Reduces repetitive networking boilerplate code
* Provides maintainable API interface definitions
* Integrates easily with Android architecture components

**Disadvantages:**

* Limited to networking operations
* Additional libraries may be needed for caching or retry strategies
* Requires proper error handling to ensure a good user experience

**Accessibility Considerations:**

* Indirect impact on accessibility through improved error messaging and system reliability

---

## Testing and Quality Assurance Tools

### JUnit4

**Role in the System Architecture:**

JUnit4 is used for unit testing application logic to verify that individual components such as ViewModels, repositories, and utility classes function correctly in isolation.

**Relevant Features for This Use Case:**

* Automated testing of core application logic
* Integration with Android Studio testing environment
* Repeatable execution of unit tests during development

**Advantages:**

* Industry-standard testing framework
* Lightweight and easy to integrate
* Supports early detection of bugs during development

**Disadvantages:**

* Does not test user interface behavior
* Requires additional frameworks for UI testing

---

### Espresso

**Role in the System Architecture:**

Espresso is used for end-to-end (E2E) testing of the Android application's user interface. It simulates real user interactions to validate navigation flows and UI functionality.

**Relevant Features for This Use Case:**

* Automated UI interaction testing
* Validation of navigation flows
* Integration with Android Studio testing tools

**Advantages:**

* Official Android UI testing framework
* Reliable synchronization with UI threads
* Allows realistic simulation of user interactions

**Disadvantages:**

* Tests can be slower than unit tests
* Limited to Android platform UI testing

---

### JaCoCo

**Role in the System Architecture:**

JaCoCo is used to measure unit test coverage within the codebase. It provides metrics such as line coverage, branch coverage, and method coverage to evaluate testing effectiveness.

**Advantages:**

* Integrated with Gradle and Android Studio
* Generates detailed coverage reports
* Helps identify untested areas of the codebase

**Disadvantages:**

* High coverage percentages do not guarantee correct logic
* Requires proper configuration within the build system

---

### SonarQube

**Role in the System Architecture:**

SonarQube is used for static code analysis and quality monitoring. It evaluates the codebase for potential bugs, security vulnerabilities, and maintainability issues.

**Advantages:**

* Continuous monitoring of code quality
* Detects bugs, code smells, and security issues
* Integrates with CI/CD pipelines

**Disadvantages:**

* Requires additional setup and configuration
* May require a dedicated server or cloud service

---

## Documentation, Design & Collaboration Tools

### Draw.io

**Role in the Architecture Process:**

Used to create architecture diagrams, domain models, and system design artifacts.

**Advantages:**

* Free and widely accessible
* Supports collaborative design work
* Easy export into documentation and reports

**Disadvantages:**

* Diagrams must be manually maintained
* No automatic synchronization with the codebase

---

### Figma

**Role in the Design Process:**

Used to design high-fidelity UI prototypes and conduct usability testing before implementation.

**Advantages:**

* Enables real-time collaboration
* Supports clickable prototypes for usability testing
* Helps identify UI consistency issues early

**Disadvantages:**

* Advanced collaboration features may require paid plans
* Designs must still be implemented manually in code

**Accessibility Considerations:**

* Built-in contrast checking tools
* Helps detect accessibility issues early in the design phase

---

## Summary and Architectural Fit

The selected technologies align with the layered client-server architecture of the system. Kotlin and Android Jetpack Compose provide a modern and maintainable foundation for the mobile application. Retrofit enables structured communication with backend services, while testing frameworks such as JUnit4 and Espresso ensure system reliability.

Quality assurance tools like JaCoCo and SonarQube support continuous monitoring of test coverage and code quality. Finally, Figma and Draw.io enable collaborative design and architectural documentation throughout the development process.

Together, these technologies provide a balanced solution that supports scalability, maintainability, accessibility, and efficient development for the campus navigation application.