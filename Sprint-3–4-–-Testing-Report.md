# Sprint 3–4 – Testing Report (Release 2)

This section describes the testing strategy and testing results for **Release 2**, which corresponds to **Sprint 3 and Sprint 4** of the project.

The objective of this testing report is to demonstrate that the implemented features have been validated through multiple testing levels:

• Unit Testing  
• Test Code Coverage  
• Acceptance Testing  
• System / End-to-End Testing  
• Usability Testing  

The application is implemented using **Kotlin and Jetpack Compose**.  
Testing is performed using the following tools:

| Category | Tool |
|--------|------|
| Programming Language | Kotlin |
| UI Framework | Jetpack Compose |
| Unit Testing | JUnit4 |
| End-to-End Testing | Espresso |
| Code Coverage | JaCoCo / SonarQube |
| Usability Testing | Figma |

---

# 6. Testing Plan and Report

---

# 6.1 Unit Testing

Unit testing is performed to validate the correctness of individual components of the application in isolation.

The project uses **JUnit4** for implementing unit tests. Tests are executed locally using **Android Studio’s test runner** and through **Gradle test tasks**.

Unit tests focus primarily on validating the application's **business logic and data manipulation components** rather than UI rendering behavior.

---

## Tools Used

| Tool | Purpose |
|-----|------|
| JUnit4 | Primary unit testing framework |
| Android Studio Test Runner | Executes tests locally |
| Gradle Test Tasks | Generates test reports |

---

## Relevant Units Tested

The following components are tested using unit tests:

### ViewModel Logic
Responsible for managing application state and business logic.

Examples:
• MapViewModel  
• Navigation state logic  
• UI state updates  

### Business Logic Classes
Responsible for application logic separate from UI.

Examples:
• MapManager  
• LocationProvider  
• MapInteractionHandler  

### Repository Layer
Responsible for retrieving and managing data sources.

Examples:
• CampusRepo  

### Utility / Helper Classes
Responsible for small reusable functionality.

Examples:
• Route providers  
• Data transformations  

---

## Components Not Suitable for Unit Testing

Certain components depend heavily on Android framework behavior and cannot be effectively unit tested.

| Component | Reason | Alternative Testing |
|----------|--------|--------------------|
| Jetpack Compose UI components | Depend on UI rendering | Espresso UI tests |
| Map interaction gestures | Require graphical environment | End-to-End testing |
| Navigation flows | Depend on Android lifecycle | System tests |

These components are instead validated using **System and End-to-End tests**.

---

## Sprint 3 Unit Test Report

Responsible Team Member(s):  
**[Insert Name(s)]**

| Metric | Value |
|------|------|
| Total Tests | ____ |
| Passed | ____ |
| Failed | ____ |
| Ignored | ____ |
| Success Rate | ____% |

Evidence screenshot: (**INSERT ANDROID STUDIO TEST REPORT SCREENSHOT**)
---

## Sprint 4 Unit Test Report

Responsible Team Member(s):  
**[Insert Name(s)]**

| Metric | Value |
|------|------|
| Total Tests | ____ |
| Passed | ____ |
| Failed | ____ |
| Ignored | ____ |
| Success Rate | ____% |

Evidence screenshot:(**INSERT ANDROID STUDIO TEST REPORT SCREENSHOT**)

---

# 6.2 Test Code Coverage (**INSERT ANDROID STUDIO TEST REPORT SCREENSHOT**)

Code coverage is used to measure how much of the application code is executed during testing.

Coverage is measured using the following tools:

| Tool | Purpose |
|-----|------|
| JaCoCo | Generates code coverage reports |
| SonarQube | Provides advanced coverage analysis and quality metrics |

The following metrics are reported:

• **Line / Statement Coverage**  
• **Branch Coverage**  
• **Function / Method Coverage**

---

## Sprint 3 Coverage Report

Responsible Team Member(s):  
**[Insert Name(s)]**

| Coverage Type | Percentage |
|---------------|------------|
| Line Coverage | ____% |
| Branch Coverage | ____% |
| Method Coverage | ____% |

Coverage screenshot:

(**INSERT JACOCO OR SONARQUBE COVERAGE SCREENSHOT**)
---

## Sprint 4 Coverage Report

Responsible Team Member(s):  
**[Insert Name(s)]**

| Coverage Type | Percentage |
|---------------|------------|
| Line Coverage | ____% |
| Branch Coverage | ____% |
| Method Coverage | ____% |

Coverage screenshot:

**INSERT COVERAGE SCREENSHOT**


---

# 6.3 Acceptance Testing

Acceptance testing ensures that the implemented features satisfy the **product owner's expectations and the acceptance criteria defined in the user stories**.

Each acceptance test is documented as a **GitHub issue labeled [acceptance-test](https://github.com/das-bhaskar/Conco-ordinates/issues?q=state%3Aopen%20label%3A%22Acceptance%20Test%22)**.

Each acceptance test includes:

• Description of the feature  
• Acceptance criteria  
• Step-by-step validation  
• Product owner feedback  

When a feature is demonstrated to the product owner, the acceptance criteria are validated step-by-step.

If the feature satisfies the requirements, the product owner **signs off by commenting on the issue**.

If improvements are required, the product owner leaves feedback for further iterations.

---

## Acceptance Test Query

Closed acceptance tests for Sprint 4 can be accessed using the following GitHub query:

---

## Acceptance Test Evidence

Examples of acceptance test issues:

• Acceptance Test #1 – INSERT ISSUE LINK  
• Acceptance Test #2 – INSERT ISSUE LINK  
• Acceptance Test #3 – INSERT ISSUE LINK  

Responsible Team Member(s):

**[Insert Name(s)]**

---

# 6.4 System / End-to-End Tests

System tests validate the **complete functionality of the application** by simulating real user interactions.

The project uses **Espresso**, which is the official Android UI testing framework.

Espresso allows automated tests to interact with the UI and verify application behavior.

---

## E2E Test Scenario 1 – Campus Map Navigation

User Story: **US-1.x**

Steps:

1. Launch application  
2. Display campus map  
3. Switch between campuses  
4. Select building markers  
5. Verify building information panel appears  

Recording evidence:
** INSERT VIDEO OR GIF LINK**
---

## E2E Test Scenario 2 – Building Selection

User Story: **US-1.x**

Steps:

1. Open campus map  
2. Tap on building marker  
3. Display building information  
4. Verify building data is correct  

Recording evidence:
**INSERT VIDEO OR GIF**
---

## E2E Test Scenario 3 – Location Detection

User Story: **US-1.x**

Steps:

1. Enable location services  
2. Open application  
3. Detect user location  
4. Display nearby buildings  

Recording evidence:
**INSERT VIDEO**
Responsible Team Member(s):

**[Insert Name(s)]**

---

# 6.5 Usability Testing

Usability testing evaluates how easily users can interact with the application interface.

For this project, usability testing was performed using **Figma prototypes** and direct user observation.

---

# 6.5.1 Metrics

The following usability metrics were used:

| Metric | Description |
|------|-------------|
| Task Completion Time | Time required to complete a task |
| Error Rate | Number of user mistakes |
| Navigation Efficiency | Number of steps required to reach a goal |
| User Satisfaction | User feedback rating |

---

# 6.5.2 Tools

During the development of the project, several tools were researched and evaluated to support software development, version control, testing, and continuous integration. The selection of tools was based on criteria such as ease of integration, compatibility with the Android development environment, team familiarity, and long-term maintainability.

### Version Control and Collaboration

**Tools Considered**
- GitHub
- GitLab
- Bitbucket

**Evaluation**

GitHub provides strong collaboration features such as pull requests, issue tracking, and integrated code reviews. GitLab also provides similar features, including built-in CI/CD pipelines. Bitbucket integrates well with Atlassian tools such as Jira.

**Selected Tool: GitHub**

GitHub was selected because it offers a well-established ecosystem for collaborative development, including pull requests, issue tracking, and code review capabilities. Additionally, the team was already familiar with GitHub workflows, which reduced onboarding time and allowed faster development.

---

### Development Environment

**Tools Considered**
- Android Studio
- IntelliJ IDEA
- Visual Studio Code

**Evaluation**

Android Studio is the official development environment for Android applications and provides built-in support for Android SDKs, layout editors, debugging tools, and device emulators. IntelliJ IDEA offers strong Java and Kotlin support but lacks specialized Android development features. Visual Studio Code is lightweight but requires multiple extensions to support Android development.

**Selected Tool: Android Studio**

Android Studio was selected because it provides native support for Android development, built-in emulators, UI design tools, and seamless integration with Gradle build systems. These features significantly improve developer productivity.

---

### Testing Framework

**Tools Considered**
- JUnit
- TestNG
- KotlinTest

**Evaluation**

JUnit is widely used for unit testing in Java and Kotlin projects and integrates well with Android Studio. TestNG provides additional configuration options but is less commonly used in Android development. KotlinTest offers Kotlin-specific features but has a smaller ecosystem.

**Selected Tool: JUnit**

JUnit was selected because it is the standard testing framework for Android applications and integrates seamlessly with Android Studio and Gradle. It also provides strong community support and extensive documentation.

---

### Continuous Integration and Code Quality

**Tools Considered**
- GitHub Actions
- Jenkins
- CircleCI

**Evaluation**

GitHub Actions provides built-in continuous integration workflows directly within GitHub repositories. Jenkins is a powerful automation server but requires additional configuration and infrastructure maintenance. CircleCI offers similar CI capabilities but requires external configuration.

**Selected Tool: GitHub Actions**

GitHub Actions was selected because it integrates directly with the repository and allows automated builds, testing, and analysis without requiring additional infrastructure. This simplifies the continuous integration pipeline and improves development efficiency.

---

### Code Quality and Coverage Tools

**Tools Considered**
- SonarQube
- JaCoCo
- CodeClimate

**Evaluation**

SonarQube provides advanced static analysis and code quality metrics. JaCoCo focuses specifically on code coverage measurement. CodeClimate offers automated code quality analysis but requires external integration.

**Selected Tools: SonarQube and JaCoCo**

SonarQube was selected for static code analysis and quality monitoring, while JaCoCo was chosen to measure code coverage for unit tests. These tools integrate well with the CI pipeline and provide detailed reports that help maintain high code quality.

---

### Summary

The selected tools provide a comprehensive environment for collaborative development, testing, and continuous integration. Their strong integration with Android development workflows and GitHub infrastructure allows the team to maintain high development efficiency and software quality throughout the project lifecycle.

---

# 6.5.3 User Group Characteristics / Load Characteristics

Usability testing participants represent the intended user group of the application.

| Attribute | Description |
|-----------|-------------|
| Age Range | ____ |
| Gender Distribution | ____ |
| Technical Expertise | ____ |
| Familiarity with campus | ____ |

These characteristics ensure the participants closely resemble the **target end-users of the application**.

---

# 6.5.4 Test Results

Usability testing produced the following results:

• Most users successfully completed map navigation tasks  
• Some users required additional guidance when switching campuses  
• Average task completion time: ____ seconds  

Evidence screenshots:
**INSERT FIGMA USABILITY REPORT**
---

# 6.5.5 Analysis and Actions

Based on the usability test results, the following improvements were identified:

| Issue | Improvement |
|------|-------------|
| Campus switch not obvious | Improve button visibility |
| Map interaction unclear | Add visual hints |
| Information panel crowded | Simplify layout |

Pull Requests implementing improvements:

• PR #___  
• PR #___  
• PR #___  

Responsible Team Member(s):

**[Insert Name(s)]**