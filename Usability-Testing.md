## Usability Testing

Usability testing is conducted to evaluate how effectively users can interact with the application and complete core navigation and map-related tasks. The objective is to identify usability issues, assess user satisfaction, and gather feedback to guide future UI improvements.

---

### Metrics

The following metrics will be used to evaluate usability:

- **Task completion rate**  
  Measures whether users are able to successfully complete assigned tasks such as switching campuses or finding a building.

- **Time to complete a task**  
  Measures how long it takes users to complete each task, indicating efficiency and ease of use.

- **User errors and mis-clicks**  
  Identifies incorrect actions, navigation mistakes, or failed attempts during task execution.

- **User satisfaction score**  
  Collected through post-test survey questions to evaluate perceived ease of use and overall experience.

- **Qualitative feedback**  
  Open-ended survey responses and observations used to identify usability pain points and improvement opportunities.

---

### Tools

The following tools are selected for usability testing:

- **Google Forms**  
  Used to design and distribute the usability testing survey. Google Forms was chosen due to its ease of use, accessibility, and ability to collect both quantitative and qualitative feedback efficiently. Here is the link to the Google Forms: https://forms.gle/JM3BnzzqG3S4jyym6

- **Task scenarios**  
  Predefined tasks such as *“switch campus”*, *“find a university building”*, and *“create a route between two locations”* are used to evaluate real user interaction with the app.

- **Screen recording and observation**  
  Screen recording allows direct observation of user behavior during task execution, helping identify navigation issues, confusion points, and interaction errors.

- **Firebase Analytics**  
  Firebase Analytics will be used as the primary in-app analytics tool to track user interactions and navigation behavior. It allows the collection of event-based data such as screen views, button clicks, feature usage, and task progression (e.g., campus switching, building selection, route creation). Firebase Analytics was selected due to its seamless integration with native Android applications, real-time event tracking, and free-tier availability, making it suitable for an academic project.

- **Firebase Crashlytics**  
  Firebase Crashlytics will be used to monitor application stability by detecting crashes and runtime errors that may occur during usability testing. Identifying crashes and performance issues helps distinguish usability problems from technical failures that could negatively impact user experience.

- **Potential additional analytics tools (optional)**  
  Depending on project scope and feasibility, additional analytics tools such as heatmap or user behavior tracking solutions may be considered to further analyze interaction patterns. These tools would be used only if they are compatible with native Android applications and align with project constraints.

---
### Alternative tools

Before selecting our usability testing tools, we conducted research on several professional usability testing platforms, including Lookback, Maze,  and other remote testing solutions commonly used in industry.

Lookback offers moderated remote testing and session recording; however, its free tier provides a very limited number of sessions, and its paid plans (starting at approximately $299 USD per month) exceed the budget constraints of this academic project.

Maze is primarily designed for prototype-based testing (e.g., Figma) and structured user flows. Since our project involves a native Android application developed in Android Studio rather than a static prototype, Maze does not fully support testing real in-app interactions and runtime behavior.


Based on these limitations, we selected a combination of moderated screen recording sessions, structured task scenarios, Google Forms surveys, and Firebase Analytics. This approach provides sufficient quantitative and qualitative data while remaining technically compatible and cost-effective for our project scope.


---

### User Group Characteristics / Load Characteristics

The usability testing will be conducted with users who have characteristics similar to the intended end-users of the application.

- **Age range:** 18–60 (yes old people go to university)  
- **Gender:** Mixed  
- **Technical expertise:** Basic to intermediate smartphone usage  
- **Profile:** University students familiar with campus navigation and mobile applications  

Although test users may not exactly represent all end-users, their characteristics closely match the target audience, making the results representative and relevant.

---

### Test Results

At the current stage, usability testing has not yet been conducted.

In a future release, the selected tools will generate results such as:
- Task completion times
- Error rates and mis-clicks
- Engagement metrics
- User satisfaction survey results

In **Release #3**, these results will be documented and compared against updated UI versions after improvements have been implemented.

---

### Analysis and Actions

Usability testing is currently under construction and will be performed in a later phase of the project.

Once the test results are available, the data will be analyzed to:
- Identify recurring usability issues
- Detect navigation and interaction bottlenecks
- Evaluate user satisfaction and perceived ease of use

Based on the analysis, specific UI improvements will be proposed and implemented.  
In **Release #3**, pull requests corresponding to these UI improvements will be included, along with a comparison between pre- and post-improvement usability results.