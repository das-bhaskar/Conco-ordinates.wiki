
# Usability Testing

Usability testing is conducted to evaluate how effectively users can interact with the application and complete core navigation and map-related tasks. The objective is to identify usability issues, assess user satisfaction, and gather feedback to guide future UI improvements.

---

# Metrics

The following usability metrics were used:

| Metric | Description |
|--------|------------|
| Task Completion Time | The time (in seconds) required for a user to complete a task. This helps measure efficiency and identify tasks that take longer than expected. |
| Task Success (Pass/Fail) | Indicates whether the user successfully completed the task without assistance. This measures overall effectiveness of the interface. |
| Number of Steps | The number of interactions (clicks/taps) required to complete a task. This helps identify inefficiencies in task flow. |
| Number of Errors | The number of mistakes made by the user during a task. This reflects how intuitive and error-resistant the interface is. |
| Number of Attempts | The number of tries required to successfully complete a task. This indicates whether users struggle or need to retry actions. |
| Rage Clicks | The number of repeated rapid clicks/taps, indicating user frustration or confusion. |
<br>
<br>

Here are aggregated data of the metrics recorded during the usability test.

| Task | Avg Time (s) | Avg Steps | Error Rate | Avg Attempts | Avg Rage Clicks | Success Rate (%) |
|------|-------------|----------|------------|--------------|-------------|------------------|
| 1 | 5.45 | 1.09 | 0.09 | 1.00 | 0.00 | 100 |
| 2 | 10.91 | 1.64 | 0.55 | 1.00 | 0.00 | 100 |
| 3 | 6.36 | 1.09 | 0.00 | 1.00 | 0.00 | 100 |
| 4 | 15.91 | 2.36 | 0.00 | 1.00 | 0.00 | 100 |
| 5 | 31.82 | 3.36 | 0.00 | 1.00 | 0.00 | 100 |
| 6 | 8.64 | 2.00 | 0.00 | 1.00 | 0.00 | 100 |
| 7 | 26.36 | 3.09 | 0.00 | 1.00 | 0.00 | 100 |
| 8 | 7.91 | 1.18 | 0.09 | 1.00 | 0.00 | 100 |
| 9 | 33.64 | 5.18 | 1.27 | 1.00 | 0.18 | 90.9 |

---

# Tools

For the usability testing, the tools selected were Google Forms and Smartlook. Google Forms was chosen because we can easily make surveys with it. The survey generated was used to gather information about user satisfaction, perceived ease of use, and overall user experience. Here is the link to the survey for the full scale usability testing: https://forms.gle/opBNFxW2fcB2cfvN8

Smartlook was selected because it provides useful usability testing features such as session recording and heatmap visualization, which allow us to observe how users interact with the application. These recordings help identify potential usability issues such as repeated taps, navigation difficulties, or confusion when interacting with the interface.
Several other usability testing tools were also considered during the research phase, but many of them require paid enterprise plans or are primarily designed for web applications. Smartlook was therefore selected because it offers the necessary features for usability analysis while remaining accessible for a student project.

Google doc was used to wrote the tasks for the full scale usability test, here is the link to the questions asked to the user: https://docs.google.com/document/d/1xQRllO8hXywbPUfI1AlKdNCVsiZBC7O6_xzkS27lu_g/edit?usp=sharing

---

# User Group Characteristics / Load Characteristics

The usability testing participants consisted mainly of individuals between 20 and 50 years old who are familiar with using smartphones and mobile applications. Although the application is primarily intended for university students, including participants with different age groups helps evaluate whether the interface is easy to use for a broader range of users.
The participants therefore represent users who may interact with the application when navigating the campus.

---

# Test Results

## Result for pilot usability testing

| Metric | Result |
|------|------|
| Number of participants | 5 |
| Tasks evaluated for each participants | 8 |
| Overall task success rate | 95% |
| Average task completion time | ≈30 seconds |
| Average user satisfaction (1–10) | 6 |

Evidence screenshots:

There were 5 recording made for 5 different pilot usability tester.
<img width="1276" height="391" alt="image" src="https://github.com/user-attachments/assets/3fc619a0-93bc-44cf-979a-513e5f5a5ff6" />

This is the heatmaps generated from the Pilot usability testing:

Map:

<img width="265" height="568" alt="image" src="https://github.com/user-attachments/assets/9c0129a0-6b27-4fea-8d84-45d77b36bd5a" />


Calendar screen:

<img width="279" height="580" alt="image" src="https://github.com/user-attachments/assets/e2cb577d-75da-4dbb-b382-b03686eecd51" />



Screenshot of first page of summary of pilot usability testing survey's answer

<img width="1067" height="730" alt="image" src="https://github.com/user-attachments/assets/544b4f74-105f-41b7-8bf8-6682617bc87f" />


Link to all the answer for the pilot usability testing: 
https://docs.google.com/spreadsheets/d/12b8gEMC9CB0_pR_UOvmJVTnJ8B2DDGEE8hGQf2BKXmc/edit?usp=sharing


---

# Analysis and Actions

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