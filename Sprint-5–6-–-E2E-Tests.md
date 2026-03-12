# System/End-2-end Tests

## Automation Tools

For our end-2-end tests we decided to use Espresso and Compose UI Test. Our application uses Jetpack Compose for all its ui and Compose generates a semantics tree with the information about the ui components. This tree cannot be accessed by Espresso alone but Compose UI Test allows interactions with the components through `testTag` attributes inserted in the production ui components. Using these two frameworks eliminates the need for additional third-party dependencies.

## Steps

For every test 