# Potential Useful Design Patterns




## Strategy pattern: 

The Strategy pattern is used in our project to allow interchangeable behaviors to be put into different components of the system. Indeed, instead of choosing to hardcode some implementations, the app actually relies on interfaces that represent numerous behaviors, while the concrete implementation is given at runtime. For example, _CalendarViewModel_ receives dependencies such as _CalendarProvider_ and _CalenderPreferences_ through constructor parameters. This makes it so that different implementations can be used in production and testing environments. Another example is the _BuildingNameProvider_, which is injected into the _LocationResolver_ class to translate building codes into readable building names. Because the behavior is defined through the interfaces, new “strategies” can be made and added without changing the existing logic. This improves extensibility and keeps the architecture very flexible at the same time as maintaining a clear separation between components. 



## Composite pattern: 

This pattern could be useful because our “places” naturally form some sort of hierarchy: campus → building → floor → room, plus POIs/amenities like washrooms and water fountains that belong to a floor or a building. The Composite design pattern would let the app treat all these elements through one common interface, instead of the situation where we need to have separate logic for campus objects, building objects, floor objects, and room objects. The main benefit we would observe is simplicity – the same features (searching inside a campus, listing children, building a navigation tree in the UI, zooming to a selected place) can work the same way at every level which would avoid some time wasting for the team when implementing their logic. Indeed, without the Composite design pattern, the code tends to become repetitive because each level needs its own special-case handling. Composite could go well with our project, better than many other patterns because the “nested structure” is the core of the domain: you cannot model multi-campus, multi-floor navigation cleanly without thinking in the direction of a tree structure.



## Adapter pattern: 

This pattern could be useful because “where is the user?” can come from different places and positions, and they don’t really behave the same way. Indeed, for outdoors, the GPS tends to work really well. As for indoors, the GPS can be inaccurate, so the app might need alternatives like a manual location selection (“I’m on Floor 8 of Hall building”). With an Adapter, the GPS, indoor positioning, or manual pin can each be “adapters” that plug into the same interface. This could be very relevant to our project because the indoor/outdoor switching could be a real navigation problem on campus, and adapters reduce vendor/SDK dependency while keeping the navigation logic stable and simple (simple and stable makes it easier to test and read for members of the team).



## Factory pattern: 

This design pattern could be useful because our app will likely handle the POI/amenity categories (water fountains, washrooms, elevators, exits, accessibility ramps, etc.), and each category may need different UI behavior: a different icon, different label text, different details panel, maybe different filtering rules, etc. If these mappings are scattered around the codebase, the app can become very messy and code smells can become more and more prominent, which makes the code harder to maintain. Also, adding a new amenity type could force changes in many files. Indeed, the Factory design pattern centralizes this creation logic in one place. That makes the system cleaner and safer to extend, which could make this design pattern very important in our project. This pattern fits our project better than many others because POI types are practically guaranteed to grow over time, and factories are a simple way to make that growth controlled and organized, helping with the team’s time management and sprint delivery.



## Facade pattern: 

This pattern could be very useful because, normally, navigation features require coordination across many parts of the system – searching for a room, selecting a campus/building/floor, converting a user position into the nearest node/point, computing a route, recalculating the route when the user deviates, updating the UI, etc. If every one of the screen/features calls all these components directly, the app ends up with duplicated code and incorrect or inconsistent behavior between screens (for example, one screen updates the floor correctly while another completely forgets to). A Facade would provide a single “Navigation API” that exposes simple operations like setDestination(), getRoute(), etc. while hiding the internal steps and dependencies. This is useful for our project because it keeps the app consistent and easier to integrate. Indeed, it also makes it simpler and cleaner making for a better code readability for the members of our team.




# Utilized Design Patterns



## Repository pattern:

The Repository pattern is used in our project to abstract access to external data sources in order for the rest of the application to not depend on the details of how data is retrieved. In the calendar feature, the **CalenderProvider** interface acts as the repository abstraction. Instead of letting the **ViewModel** to communicate directly with the Google Calendar API, **CalenderViewModel** interacts only with this interface. The concrete implementation that we used in production is **GoogleCalendarProvider**, which does the network requests using **OkHttpClient**. As for testing, a **MockCalendarProvider** can be used to return predefined in-memory data without making any network calls. Indeed, this design ensures that the business logic in the **ViewModel** remains independent and separated from the data source implementation. Thus, due to this, the system becomes easier to test as well as to maintain, and even becomes more flexible as the data source can be changed without modifying the UI or the **ViewModel** layer.

Source Code:
• [CalendarProvider.kt](http://calendarprovider.kt/) (app/src/main/java/com/example/myapplication/logic/CalendarProvider.kt)
• Google[CalendarProvider](http://googlecalendarprovider.kt/) class (app/src/main/java/com/example/myapplication/logic/CalendarProvider.kt)
• MockCalendarProvider class (app/src/main/java/com/example/myapplication/logic/CalendarProvider.kt)


## Strategy pattern: 

The Strategy pattern is used in our project to allow interchangeable behaviors to be put into different components of the system. Indeed, instead of choosing to hardcode some implementations, the app actually relies on interfaces that represent numerous behaviors, while the concrete implementation is given at runtime. For example, **CalendarViewModel** receives dependencies such as **CalendarProvider** and **CalendarPreferences** through constructor parameters. This makes it so that different implementations can be used in production and testing environments. Another example is the **BuildingNameProvider**, which is injected into the **LocationResolver** class to translate building codes into readable building names. Because the behavior is defined through the interfaces, new “strategies” can be made and added without changing the existing logic. This improves extensibility and keeps the architecture very flexible at the same time as maintaining a clear separation between components. 

Source Code:
• [CalendarViewModel.kt](http://calendarviewmodel.kt/) (app/src/main/java/com/example/myapplication/ui/viewmodel/CalendarViewModel.kt)
• [BuildingNameProvider.kt](http://buildingnameprovider.kt/) (app/src/main/java/com/example/myapplication/data/BuildingNameProvider.kt)
• [LocationResolver.kt](http://locationresolver.kt/) (app/src/main/java/com/example/myapplication/logic/LocationResolver.kt)


## Observer pattern:

The Observer pattern is used to keep the user interface completely synchronized with the app state. Indeed, in our project, this pattern is implemented through Jetpack Compose’s reactive state system. The **ViewModels** show observable state values using **mutableStateOf**, which allows UI components to automatically react to changes in the app state. For example, **CalendarViewModel** exposes a **CalendarState** object and related values such as **weekEvents** and **nextUpcomingEvent**. These values are seen by UI elements such as **CalendarScreen, WeekCalendarView, and NextClassPill**. When the state has a change, the Compose framework automatically changes in its turn the affected UI components. A similar mechanism is used in the map feature, where **MapViewModel** exposes **uiBuildingState**, which is observed by **MapScreen**. Indeed, this approach removes the need for manual listeners or callbacks and makes sure that the UI always shows the latest app state.

Source Code: \n
• [CalendarViewModel.kt](http://calendarviewmodel.kt/) (app/src/main/java/com/example/myapplication/ui/viewmodel/CalendarViewModel.kt)
• [MapViewModel.kt](http://mapviewmodel.kt/) (app/src/main/java/com/example/myapplication/ui/viewmodel/[MapViewModel.kt](http://mapviewmodel.kt/))
• [CalendarScreen.kt](http://calendarscreen.kt/) (app/src/main/java/com/example/myapplication/ui/screens/CalendarScreen.kt)


## State machine pattern:

The State Machine pattern is used in the calendar feature to represent the lifecycle of the UI in a clear and comprehensive manner. Indeed, instead of relying on many boolean flags to represent all the different states of the interface, the system defines a sealed class called **CalendarState**. This class models all the possible states that the calendar screen can be in, including **Idle, Loading, SelectingCalendar, and Error**. So, because the state is implemented as a sealed class, the compiler makes sure that all possible states are to be handled explicitly in when expressions. This makes sure that there is no state that is accidentally ignored. The state transitions are simply managed inside **CalendarViewModel**, while the UI observes the current state and gives the appropriate interface in its turn. This approach makes ambiguous or impossible UI states disappear and also makes the overall application behavior easier to understand and maintain.

Source Code:
• [CalendarViewModel.kt](http://calendarviewmodel.kt/) (app/src/main/java/com/example/myapplication/ui/viewmodel/CalendarViewModel.kt)


## Value object pattern:

The Value Object pattern is used to represent domain data as immutable objects that hold meaning but do not contain complicated behavior. In our project, classes such as **ParsedLocation, LocationResult, and ResolvedCalendarEvent** are implemented as value objects. Indeed, these objects encapsulate the structured data that is shared across the app. For example, **ResolvedCalendarEvent** combines both **CalendarEvent** and a **LocationResult**, which allows the UI to show event information as well as the parsed location details together. Furthermore, since these objects are immutable, they can safely be passed between components without introducing any side effects. Thus, this improves reliability and makes for a better domain model, simplifying the system.

Source Code: /n
• ParsedLocation (app/src/main/java/com/example/myapplication/logic/LocationResolver.kt)
• [LocationResolver.kt](http://locationresult.kt/) (app/src/main/java/com/example/myapplication/logic/LocationResolver.kt)


## Dependency injection pattern:

Dependency Injection is used throughout the project in order to separate the creation of objects from their usage. Instead of allowing classes to create their own dependencies internally, all the required components are given externally through constructor parameters. The main composition root of the app is **MapsActivity.onCreate**, where the main components of the system are instantiated and all connected together. For example, **AuthRepository** receives a **GoogleSignInClient**, while **GoogleCalendarProvider** receives an **OkHttpClient**. Then, these dependencies are passed into **ViewModels** and all the other components that require them as well. This design improves testability by a big margin, since any dependency can very easily be changed by a mock implementation. It also reduces the amount of coupling between components and also aligns the architecture with the Dependency Inversion principle.

Source Code:
• [MapsActivity.kt](http://mapsactivity.kt/) (app/src/main/java/com/example/myapplication/MapsActivity.kt)
• [GoogleCalendarProvider](http://googlecalendarprovider.kt/) class (app/src/main/java/com/example/myapplication/logic/CalendarProvider.kt)


## Use case pattern:

The Use Case pattern is used in our project to encapsulate specific pieces of business logic into dedicated classes that each have a single responsibility. In our project, the **LocationResolver** class basically acts as a use case that is responsible for converting a raw location string from a calendar event into a structured **LocationResult**. Before, this parsing logic was embedded inside data classes like **CalendarEvent**, which made the code a little harder to maintain and also did not respect separation of concerns. By putting this logic into a dedicated class, the application indeed separates the data representation from domain logic. **CalendarViewModel** simply calls **locationResolver.resolve(event.location)** to get the structured location information. This approach makes for better modularity and also makes sure that the changes to the location parsing logic can be made in one place without affecting the rest of the system and cause irreversible damage.

Source Code: 
• [LocationResolver.kt](http://locationresolver.kt/) (app/src/main/java/com/example/myapplication/logic/LocationResolver.kt)


## Atomic update pattern:

The Atomic Update pattern is used in the map navigation feature to ensure that the UI state changes occur in a single consistent operation. In **MapViewModel**, the methods such as **navigateToBuildingCode()** compute all necessary state values before applying them using a **copy()** operation on the **uiBuildingState object**. This makes sure that the UI never sees an incomplete updated state. For example, when a new destination building is selected, the destination name, building information, route reset, and navigation mode are all updated together in one atomic state assignment. Only after this update is the system able to perform other operations such as route calculation. This design prevents the inconsistent UI behavior, such as showing a new destination while still showing an old route polyline. As a result, the map interface remains very stable and avoids flickering or frustrating inconsistencies.

Source Code:
• [MapViewModel.kt](http://mapviewmodel.kt/) (app/src/main/java/com/example/myapplication/ui/viewmodel/MapViewModel.kt)
