# 4.7 External Libraries

This section lists the external libraries and frameworks investigated for the implementation of the system. For each functionality, multiple alternatives were researched before selecting the final technology used in the implementation. The final selections were based on criteria such as developer familiarity, quality of documentation, frequency of updates, security considerations, and ease of use of the API.

---

## Programming Language

### Selected: Kotlin

Kotlin is the primary programming language used for the Android application.

**Alternatives Investigated**

| Language | Reason Not Selected |
|--------|---------------------|
| Java | More verbose and requires significantly more boilerplate code. Kotlin provides modern language features and null safety. |

**Selection Justification**

Kotlin was selected because it is officially supported by Google for Android development and has strong ecosystem support. The development team has prior familiarity with Kotlin, which reduces development time and improves maintainability. Kotlin also receives frequent updates and has strong security features such as null safety, reducing common runtime errors. Additionally, Kotlin provides a simpler and more expressive API compared to Java.

---

## Mobile UI Framework

### Selected: Jetpack Compose

Jetpack Compose is used to build the user interface of the Android application using a declarative UI approach.

**Alternatives Investigated**

| Framework | Reason Not Selected |
|-----------|--------------------|
| XML-based Android UI | Requires more boilerplate code and results in less maintainable UI logic compared to Compose. |
| Unity | Provides powerful 3D capabilities but introduces unnecessary complexity for a navigation application. |

**Selection Justification**

Jetpack Compose was selected because it simplifies UI development through a declarative programming model. The framework integrates directly with the Android ecosystem and is actively maintained by Google, ensuring long-term support and frequent updates. The API is easier to use and reduces UI boilerplate code compared to traditional XML-based layouts. The team also has familiarity with Compose from previous Android development work.

---

## Networking Library

### Selected: Retrofit

Retrofit is used to handle communication between the mobile application and external REST APIs.

**Alternatives Investigated**

| Library | Reason Not Selected |
|--------|---------------------|
| OkHttp | Provides low-level HTTP functionality but requires more manual implementation of API interfaces. |
| Volley | Suitable for simple networking tasks but less flexible for structured REST API communication. |

**Selection Justification**

Retrofit was selected because it simplifies HTTP networking through a clean and easy-to-use API interface. It supports automatic serialization of JSON responses using libraries such as Gson or Moshi. Retrofit is widely used in Android development, well documented, and actively maintained. Its structured approach improves code maintainability and reduces networking boilerplate compared to lower-level libraries.

---

## Unit Testing Framework

### Selected: JUnit4

JUnit4 is used to implement automated unit tests for application logic.

**Alternatives Investigated**

| Framework | Reason Not Selected |
|----------|--------------------|
| JUnit5 | Not fully supported by all Android testing environments. |
| TestNG | Less commonly used in Android projects compared to JUnit. |

**Selection Justification**

JUnit4 was selected because it is the standard unit testing framework for Android development and integrates directly with Android Studio. The framework is stable, widely used, and supported by extensive documentation. The development team also has familiarity with JUnit, which simplifies test development and maintenance.

---

## UI / End-to-End Testing Framework

### Selected: Espresso

Espresso is used to perform automated user interface testing of the Android application.

**Alternatives Investigated**

| Framework | Reason Not Selected |
|----------|--------------------|
| UI Automator | More suited for cross-app testing rather than testing within a single application. |
| Appium | Designed for cross-platform testing but introduces additional setup complexity. |

**Selection Justification**

Espresso was selected because it is the official Android UI testing framework and integrates directly with Android Studio. It provides reliable synchronization with the Android UI thread, making UI tests more stable. The API is designed specifically for Android applications and simplifies writing automated UI interaction tests.

---

## Code Coverage and Static Analysis

### Selected: JaCoCo and SonarQube

These tools are used to monitor test coverage and maintain code quality.

**Alternatives Investigated**

| Tool | Reason Not Selected |
|------|--------------------|
| Cobertura | Less commonly used in modern Android projects. |
| PMD | Focuses primarily on static analysis rather than test coverage reporting. |

**Selection Justification**

JaCoCo was selected because it integrates directly with Gradle and Android Studio to provide detailed coverage reports for unit tests. SonarQube was selected to perform static code analysis and detect code smells, bugs, and potential security vulnerabilities. Both tools are widely used in professional development environments and support continuous integration workflows.

---

## Usability Testing Tool

### Selected: Figma

Figma is used to design high-fidelity prototypes and conduct usability testing before implementation.

**Alternatives Investigated**

| Tool | Reason Not Selected |
|------|--------------------|
| Adobe XD | Requires additional licensing and has less collaborative functionality for teams. |
| Sketch | Limited platform support compared to Figma. |

**Selection Justification**

Figma was selected because it provides real-time collaboration features that allow multiple team members to work on the same design simultaneously. The tool also allows the creation of interactive prototypes that can be used for usability testing. Its cloud-based nature simplifies sharing designs and collecting feedback from users.

---

## Summary

The selected technologies were chosen based on developer familiarity, quality of documentation, frequency of updates, security considerations, and ease of integration with the Android development ecosystem. Each selected library provides strong community support and improves development efficiency while ensuring the maintainability and scalability of the system.