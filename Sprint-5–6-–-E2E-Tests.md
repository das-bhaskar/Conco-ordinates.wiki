# System/End-2-end Tests

## Automation Tools

Following team discussions and project requirements clarification, we decided to transition from Espresso to Maestro for our end-to-end tests. While Espresso is a strong testing tool for Android code bases, it does not natively support test recordings which is a big part of our tests requirements.

For our end-2-end tests we decided to use Espresso and Compose UI Test. Our application uses Jetpack Compose for all its ui and Compose generates a semantics tree with the information about the ui components. This tree cannot be accessed by Espresso alone but Compose UI Test allows interactions with the components through `testTag` attributes inserted in the production ui components. Using these two frameworks eliminates the need for additional third-party dependencies.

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