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
Jetpack is a collection of Android libraries that simplify UI development and ensure modern app architecture.

**Pros:**
- Provides reusable components and modern architecture patterns (ViewModel, LiveData, Navigation)
- Strong community support
- Built-in accessibility features (TalkBack support, content descriptions)

**Cons:**
- Requires learning Android-specific patterns and APIs
- Limited to Android ecosystem

**Accessibility Notes:**
- Supports semantic UI components
- Provides tools for accessibility testing and screen reader compatibility

---

#### Unity 
**Description:**  
Unity is a cross-platform game engine for creating 2D/3D interactive applications, which can be integrated with Android apps.

**Pros:**
- Excellent for 3D visualization, maps, and AR features
- Large library of plugins and assets
- Supports cross-platform deployment

**Cons:**
- Steep learning curve for mobile integration
- Increases app size
- Might require bridging between Unity and native Android code

**Accessibility Notes:**
- Unity has accessibility plugins, but many accessibility features must be implemented manually

---

### Backend / Networking Libraries

#### Retrofit
**Description:**  
A type-safe HTTP client for Android and Java, commonly used for REST APIs.

**Pros:**
- Simplifies API calls and parsing JSON
- Large community and documentation
- Supports asynchronous requests

**Cons:**
- Requires learning annotations and data models

**Accessibility Notes:**
- Backend APIs should provide readable error messages that frontend can use for accessibility purposes


---

### Diagramming & Documentation Tools

#### Draw.io
**Description:**  
Tool for creating diagrams such as domain models and component diagrams.

**Pros:**
- Free and easy to use
- Integrates with GitHub
- Supports UML diagrams

**Cons:**
- Manual updates required
- Limited real-time collaboration

#### Figma
**Description:**  
Collaborative UI design and prototyping tool.

**Pros:**
- Real-time collaboration and feedback
- Easy to share mockups
- Accessibility testing features for color contrast and layout

**Cons:**
- Requires internet access
- Some advanced features require a paid plan

**Accessibility Notes:**
- Useful for designing inclusive interfaces and checking contrast ratios

---

### Summary
The selected libraries and frameworks were investigated based on:
- Project requirements and platform (Android + optional Unity)
- Team experience
- Accessibility and inclusivity needs

**Priority** will be given to tools that support:
- Inclusive and accessible design  
- Scalability and maintainability  
- Smooth integration within Android Studio and potential Unity modules