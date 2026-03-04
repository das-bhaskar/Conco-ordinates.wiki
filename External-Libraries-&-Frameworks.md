# 4.7 External Libraries

This section lists the external libraries and frameworks that were investigated for the implementation of the system. For each major functionality, several possible libraries were researched before selecting the technologies used in the final implementation. The final choices were based on factors such as developer familiarity, quality of documentation, frequency of updates, security considerations, and how easy the API is to work with during development.

---

## Programming Language

### Selected: Kotlin

Kotlin is the primary programming language used for developing the Android application.

**Alternatives Investigated**

| Language | Reason Not Selected |
|--------|---------------------|
| Java | More verbose and requires significantly more boilerplate code. Kotlin provides modern language features and built-in null safety. |

**Selection Justification**

Kotlin was selected because it is officially supported by Google for Android development and is widely used in modern Android applications. The development team already has familiarity with Kotlin, which makes development faster and easier to maintain. Kotlin also receives frequent updates and includes security features such as null safety that help prevent common runtime errors. In addition, the language offers a cleaner and more concise API compared to Java.

---

## Mobile UI Framework

### Selected: Jetpack Compose

Jetpack Compose is used to build the user interface of the Android application using a declarative UI approach.

**Alternatives Investigated**

| Framework | Reason Not Selected |
|-----------|--------------------|
| XML-based Android UI | Requires more boilerplate code and results in less maintainable UI logic compared to Compose. |
| Unity | Provides powerful 3D capabilities but introduces unnecessary complexity for a campus navigation application. |

**Selection Justification**

Jetpack Compose was selected because it simplifies UI development by allowing developers to build interfaces using a declarative programming model. It integrates directly with the Android ecosystem and is actively maintained by Google, which means it receives frequent updates and long-term support. The API is also easier to use and reduces the amount of UI boilerplate compared to traditional XML layouts. The development team also had previous exposure to Compose, which helped reduce the learning curve.

---

## Networking Library

### Selected: Retrofit

Retrofit is used to manage communication between the mobile application and external REST APIs.

**Alternatives Investigated**

| Library | Reason Not Selected |
|--------|---------------------|
| OkHttp | Provides low-level HTTP functionality but requires more manual setup for defining API interfaces. |
| Volley | Suitable for simple networking tasks but less flexible for structured REST API communication. |

**Selection Justification**

Retrofit was selected because it simplifies HTTP networking through a clear and easy-to-use API interface. It allows developers to define API endpoints in a structured way and automatically handles request and response conversion using serializers such as Gson or Moshi. Retrofit is widely used in Android development and is commonly recommended in official documentation and tutorials. Its strong community support and frequent updates also make it a reliable choice for long-term projects.

---

## Unit Testing Framework

### Selected: JUnit4

JUnit4 is used to implement automated unit tests for the application’s core logic.

**Alternatives Investigated**

| Framework | Reason Not Selected |
|----------|--------------------|
| JUnit5 | Not fully supported by all Android testing environments. |
| TestNG | Less commonly used in Android projects and has less integration with Android Studio. |

**Selection Justification**

JUnit4 was selected because it is the standard unit testing framework used in most Android projects. It integrates directly with Android Studio and the Gradle build system, making it easy to run automated tests during development. The framework is stable, well documented, and widely supported by the Android development community. The team also has prior experience with JUnit, which makes writing and maintaining tests more efficient.

---

## UI / End-to-End Testing Framework

### Selected: Espresso

Espresso is used to perform automated UI testing of the Android application.

**Alternatives Investigated**

| Framework | Reason Not Selected |
|----------|--------------------|
| UI Automator | Better suited for cross-application testing rather than testing a single application. |
| Appium | Designed for cross-platform testing but requires additional configuration and setup. |

**Selection Justification**

Espresso was selected because it is the official Android UI testing framework and integrates directly with Android Studio. It allows developers to simulate real user interactions such as clicking buttons or navigating between screens. Espresso also automatically synchronizes with the UI thread, which makes tests more reliable and easier to maintain compared to other UI testing tools.

---

## Code Coverage and Static Analysis

### Selected: JaCoCo and SonarQube

These tools are used to monitor test coverage and maintain overall code quality.

**Alternatives Investigated**

| Tool | Reason Not Selected |
|------|--------------------|
| Cobertura | Less commonly used in modern Android projects and has weaker Gradle integration. |
| PMD | Primarily focused on static analysis rather than code coverage reporting. |

**Selection Justification**

JaCoCo was selected because it integrates directly with Gradle and Android Studio to provide detailed reports on unit test coverage. It helps identify parts of the codebase that are not being tested. SonarQube was selected to perform static code analysis and detect issues such as code smells, potential bugs, and maintainability problems. Both tools are widely used in professional development environments and support continuous quality monitoring.

---

## Usability Testing Tool

### Selected: Figma

Figma is used to design the interface prototypes and conduct usability testing before implementation.

**Alternatives Investigated**

| Tool | Reason Not Selected |
|------|--------------------|
| Adobe XD | Requires additional licensing and has fewer collaborative features for team projects. |
| Sketch | Limited platform support compared to Figma. |

**Selection Justification**

Figma was selected because it allows team members to collaborate on interface designs in real time. The tool makes it easy to create interactive prototypes that can be shared with users for usability testing. Since Figma is cloud-based, designs can be accessed and updated easily by all team members without needing additional software installations.

---

## Summary

The selected technologies were chosen after comparing several alternatives for each major functionality. The final choices were based on developer familiarity, ease of use of the APIs, quality of documentation, frequency of updates, and overall reliability. These libraries and tools also integrate well with the Android development ecosystem, which helps improve development efficiency while ensuring the maintainability and scalability of the system.