# System/End-2-end Tests

## Automation Tools

Following team discussions and project requirements clarification, we decided to transition from Espresso to Maestro for our end-to-end tests. While Espresso is a strong testing tool for Android code bases, it does not natively support test recordings which is a big part of our tests requirements. On the other hand, Maestro offers built-in support for recording test runs, making it easy to demonstrate test execution and document results. This change allows us to better meet the project requirements while maintaining good testing coverage.

## Structure

Every test fllows the following structure:

```yaml
# [US-00]: This annotation refences the User Story that is being tested.
# 
# This comment states that particular US does not have its own flow since it is tested implicitly.

appId: com.example.myapplication
---
# Test implementation
```

## Example (US-1.1)

```yaml

# US-1.1: As a Student, I want the ability to access the map of SGW Campus so I can easily navigate within the campus.

appId: com.example.myapplication
---
# Set user location out of campus (Starbucks, Brossard)
- setLocation:
    latitude: 45.4377
    longitude: -73.47379
- launchApp:
    clearState: true
- assertVisible:
    id: "campus_toggle"
- assertVisible:
    text: "Search buildings or addresses..."
- assertVisible:
    text: "SGW"
- assertVisible:
    text: "LOY"
- assertVisible:
    text: "Map"
- assertVisible:
    text: "Schedule"

- tapOn:
    point: "80%, 83%"
- waitForAnimationToEnd:
    timeout: 5000

- tapOn:
    text: "SGW"
- waitForAnimationToEnd:
    timeout: 5000

- assertVisible:
    text: "Search buildings or addresses..."
- assertVisible:
    text: "SGW"
- assertVisible:
    text: "LOY"
- assertVisible:
    text: "Map"
- assertVisible:
    text: "Schedule"
```