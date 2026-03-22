# System/End-2-end Tests

## Automation Tools

Following team discussions and project requirements clarification, we decided to transition from Espresso to Maestro for our end-to-end tests. While Espresso is a strong testing tool for Android code bases, it does not natively support test recordings which is a big part of our tests requirements. On the other hand, Maestro offers built-in support for recording test runs, making it easy to demonstrate test execution and document results. This change allows us to better meet the project requirements while maintaining good testing coverage.

## Structure

Every test is seperated into 3 sections and follows the following structure:

```kotlin
/**
* [US-00]: This annotation refences the User Story that is being tested.
* [Test]: This annotation is a brief explanation of what is tested. 
*/

@Test
fun exampleE2ETest() {
/**
* Step 1 : Initialization - This step simply sets the starting states of the app.
*/

// Initialization code

/**
* Step 2 : Action - This step executes the user interactions with the app.
*/

// Action code

/**
* Step 3 : Assertion - This step asserts that the app's components are displayed accordingly, that the proper states are selected, etc. 
* (Validation)
*/

// Assertion code
}
```