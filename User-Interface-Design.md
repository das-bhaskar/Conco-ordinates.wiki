# Personas

This section describes representative users of the system. The personas were designed to reflect diverse user needs, including accessibility considerations for people with disabilities, limited literacy, and marginalized backgrounds.

---

## Persona 1: Alex Thompson – Visually Impaired User

**Age:** 24  
**Background:** University student with partial vision loss  
**Technical proficiency:** Medium  
**Assistive tools:** Screen reader (NVDA), keyboard navigation  

### Goals
- Access all system features without relying on visual cues
- Navigate efficiently using a keyboard
- Receive clear feedback from the system

### Tasks
- Navigate pages using keyboard shortcuts
- Navigate and read notifications
- Review text-based content

### Accessibility Considerations
- Proper ARIA labels for all UI components
- Logical tab order
- No reliance on color alone to convey information
- Screen-reader-friendly error messages

---

## Persona 2: Maria Gonzalez – Color-Blind User

**Age:** 31  
**Background:** Office worker managing multiple tasks  
**Technical proficiency:** High  
**Disability:** Red–green color blindness  

### Goals
- Quickly understand system status and feedback
- Avoid confusion caused by color-dependent interfaces

### Tasks
- Track task progress
- Interpret success, warning, and error messages
- Use dashboards and status indicators

### Accessibility Considerations
- Use icons and text labels in addition to colors
- High-contrast UI design
- Avoid red/green-only indicators

---

## Persona 3: Ahmed Hassan – User with Limited Literacy

**Age:** 42  
**Background:** Gig worker with limited reading proficiency  
**Technical proficiency:** Low  
**Language proficiency:** Basic English  

### Goals
- Understand system actions with minimal reading
- Complete tasks without complex instructions

### Tasks
- Follow step-by-step workflows
- Submit simple requests
- Understand confirmation and error messages

### Accessibility Considerations
- Simple and clear language
- Use of icons and visual cues
- Avoid technical jargon
- Short instructions and clear feedback



# Equity

Ensuring that our software is accessible to as many people as possible is a key design consideration. Accessibility not only improves usability for people with disabilities but also makes the system more inclusive for all users, including illiterate or marginalized populations.

### 1. Users with Disabilities
- **Color-blind users**: We ensure that color is not the only means of conveying information. Use high-contrast palettes and text labels alongside color coding.
- **Blind or visually impaired users**: The UI supports screen readers and provides descriptive alt text for images and icons.
- **Users with motor impairments**: Keyboard navigation is fully supported, and buttons are large enough to accommodate users with limited dexterity.

### 2. Users with limited reading skills
- Use clear icons, visual cues, and minimal text.
- Provide tooltips or visual explanations for important actions.
- Avoid complex jargon and technical language.

### 3. Marginalized Users
- Ensure that color, language, and UI design are culturally neutral.
- Avoid assumptions about gender, ethnicity, or socioeconomic status.
- Design workflows that are simple and intuitive, reducing barriers to entry.


# UI Mockups 

This page presents the UI mockups for the user stories planned for Sprint 2. Accessibility considerations were incorporated to ensure usability for a diverse set of users.

---

## Mockup 1: Login Screen


![login](https://github.com/user-attachments/assets/c7a5703e-ab7a-4985-8e08-39fa1cd2c0c0)



**Description:**  
The login screen allows users to authenticate using their credentials. The layout is simple and avoids unnecessary distractions to support ease of use.

**Accessibility Considerations:**
- High-contrast text and buttons
- Keyboard-accessible input fields
- Labels associated with all input fields


---

## Mockup 2: Campus Selection Screen


![campus](https://github.com/user-attachments/assets/588d8ff1-e453-49c1-8427-7e2f2bba9c58)


**Description:**  
This screen allows users to select a campus from a list of available options before accessing the map.

**Accessibility Considerations:**
- Large selectable buttons for each campus
- Text labels in addition to icons
- Logical tab order for keyboard navigation


---

## Mockup 3: Map View

![map](https://github.com/user-attachments/assets/d26d69de-6ccf-4f17-a5ee-b4741a17ce0e)

**Description:**  
The map view displays the campus map with interactive elements that allow users to explore buildings and routes.

**Accessibility Considerations:**
- Zoom controls accessible via keyboard
- High-contrast markers for buildings
- Text-based alternatives for map information


---

## Mockup 4: Building and Floor Selection


![building](https://github.com/user-attachments/assets/c06713da-7b7a-403e-9dc8-16aab017bbaa)

**Description:**  
This screen allows users to choose a building and specific floor using a simple selection interface.

**Accessibility Considerations:**
- Clearly labeled dropdowns or buttons
- No reliance on drag-and-drop interactions
- Visual and text feedback for selected options


---

## Summary
The UI mockups support the user stories planned for Sprint 2 and incorporate accessibility considerations for users with diverse needs. Feedback from the product owner will be addressed during Sprint 2 implementation.
