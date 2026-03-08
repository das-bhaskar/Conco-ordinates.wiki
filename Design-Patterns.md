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
