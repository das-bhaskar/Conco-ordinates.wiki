# Overview
>Describe the architectural style adopted and justify.
# Domain Model
<img width="2301" height="850" alt="Domain-Model" src="https://github.com/user-attachments/assets/c7fbe9ae-ab4c-44c0-8630-ee6e16fdba86" />

# Component Diagram
<img width="1257" height="647" alt="image" src="https://github.com/user-attachments/assets/69e629d3-d00a-470c-8750-510b3598e4a3" />

# ER Diagram
>Example Below
<img width="360" height="137" alt="image" src="https://github.com/user-attachments/assets/76898942-a56f-41a0-8d31-7212e8582c81" />

# Class Diagram
<img width="1532" height="1172" alt="image" src="https://github.com/user-attachments/assets/002b49c2-7a6e-4dfb-80ea-60421ad71dfe" />

# Design Patterns
## Strategy Design Pattern

### Description
The Strategy design pattern is a behavioral design pattern that defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime. Instead of implementing multiple conditional statements within a single class, the Strategy pattern delegates the algorithmic behavior to separate strategy classes that share a common interface.

This pattern allows the system to select or switch between different behaviors dynamically without modifying the client code. Each strategy implements the same interface but provides a different implementation of the algorithm.

---

### Justification for Use in This Project
The Strategy pattern is well-suited for this project because the system must support multiple variations of behavior that may change over time or depend on user preferences, system configuration, or accessibility needs.

Using the Strategy pattern provides the following benefits:

- **Improved maintainability:** New behaviors can be added without modifying existing code, reducing the risk of introducing bugs.
- **Open/Closed Principle compliance:** The system is open for extension but closed for modification.
- **Reduced conditional logic:** Replaces large `if-else` or `switch` statements with clean, modular strategy implementations.
- **Runtime flexibility:** Allows the system to select or change behavior dynamically at runtime.
- **Better testability:** Each strategy can be tested independently.

---

### Application in the Project
In this project, the Strategy pattern can be applied in scenarios such as:

- Different data processing or validation rules depending on user roles
- Multiple notification delivery methods (e.g., visual, text-based, accessible formats)
- Alternative UI interaction strategies for accessibility (keyboard navigation vs mouse interaction)
- Different sorting, filtering, or recommendation behaviors

By encapsulating these behaviors as separate strategies, the system remains flexible, scalable, and easier to evolve as requirements change.

---

### Impact on Accessibility
The Strategy pattern supports accessibility by allowing the system to provide different interaction or presentation strategies for users with different needs. For example, the application can dynamically select an accessible interaction strategy for users relying on keyboard navigation or screen readers, without changing the core system logic.

---

### Conclusion
The Strategy design pattern enhances the modularity and extensibility of the system while supporting future growth and accessibility requirements. Its use in this project aligns with best practices in object-oriented design and contributes to a clean and maintainable architecture.

# External Libraries and Frameworks

This section explores external libraries and frameworks that were investigated for the project. Each option is evaluated based on **usability, scalability, learning curve, and accessibility support**.

---

### Frontend / UI Frameworks

#### Android SDK (Jetpack)

**Description:**  
Android SDK is a set of libraries that helps in the creation of an android application by handling things such as maps, user interface and background tasks. 

**Key features that library can help with**  
* Support for both SGW and Loyola Campus maps 
* Toggle button
* Pop-up info 
* Google API for outdoor directions 

**Pros:**
* Developped by Google, easy integration with android and reliable, components like Navigation, Room and WorkManager can help us save time on certain tasks such as UI navigation, background tasks, etc. 
* Jetpack is updated regularly, helps compability with latest Android features, allowing out app to evolve continuously 
* Libraries come with simple and well documented APIs, will simplify the integration process of the app

**Cons:**
* Certain libraries can have a learning curve if not familiar with it, for example JetPack Compose 

**Accessibility Notes:**
- Supports semantic UI components
- Provides tools for accessibility testing and screen reader compatibility

---

#### Unity 

**Description:**  
Unity is a tool used for creating 3D games and simulations and can also be used for creating interactive applications. 

**Key features that library can help with**  
* Complex navigation logic for indoor and outdoor directions

**Pros:**
* Excellent 3D environments, can be useful for rendering 3D views of buildings and navigation paths. 
* Good scalability. Unity lets users scale their projects across different platforms, which can come in handy if we decide to expand beyond Android. 

**Cons:**
* Unity's 3D modeling capabilities can be seen as "overkill" for this project's required navigation system. 
* The implementation of Unity in a project that only requires basic map handling would add complexity and slow down the developpement process of certain features

**Accessibility Notes:**
- Unity has accessibility plugins, but many accessibility features must be implemented manually

---

### Backend / Networking Libraries

#### Retrofit

**Description:**  
HTTP client for Android and Java that helps prevent errors by ensuring with the correct type of data, basically simplifying the developpement and integration of APIs. 

**Key features that library can help with**  
* API integration (Google, Concordia) 

**Pros:**
* Makes the integration of external APIs less complex by simplifying the process of making HTTP requests.
* The library abstracts most of the complexity of HTTP networking, makes the interface very easy to use. 

**Cons:**
* Focuses solely on networking, does not provide any extra features such as UI components.

**Accessibility Notes:**
- Backend APIs should provide readable error messages that frontend can use for accessibility purposes


---

### Diagramming & Documentation Tools

#### Draw.io
**Description:**  
Tool for creating diagrams such as domain models and component diagrams.

**Pros:**
* Free of cost
* Simple and intuative to use, allows for users to create multiple types of diagrams and documentation that can be useful to the project. 
* Draw.io is cloud based, allowing collabration between team members
* Allows for easy export to our developpement environment, useful for documentation. 

**Cons:**
* Does not provide any type of automation or being able to link certain diagrams with code, meaning that diagrams need to be manually updated when the porject evolves. 

#### Figma
**Description:**  
Collaborative UI design and prototyping tool.

**Pros:**
* Provides more advanced collboration tools than draw.io, allows for teams members to work at the same time on designs. 
* Cloud-based, allowing accessibility from all devices. 
* Provides tools for usability testing, helping us get feeback on our UI prototypes, allowing us to review our prototypes and make the necessary modifications. 

**Cons:**
- Some advanced features require a paid plan

**Accessibility Notes:**
- Useful for designing inclusive interfaces and checking contrast ratios

---

### Summary
Different tools and libraries were considered as they all offer different functionalities that can be useful for cetain parts of the entire project. For the scope of this project, Jetpack is a strong candidate, it would help us with the important requirements such as UI components, network operations, and data management. Draw.io and Figma are both excellent tools for designing the diagrams needed for the success of the project such as the component diagram, the domain model, class diagram, etc. Further evaluation of the integration complexity and performance of these libraries will guide the final decision-making process.  

The selected libraries and frameworks were investigated based on:
- Project requirements and platform (Android + optional Unity)
- Team experience
- Accessibility and inclusivity needs

**Priority** will be given to tools that support:
- Inclusive and accessible design  
- Scalability and maintainability  
- Smooth integration within Android Studio and potential Unity modules