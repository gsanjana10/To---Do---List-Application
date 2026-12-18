
<div align="center">

# 📝 To-Do List Application

### A Simple and Interactive Daily Task Management Application

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-222222?style=for-the-badge&logo=github&logoColor=white)

**Frontend Development • DOM Manipulation • Event Handling • Task Management**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Launch%20Application-EC4899?style=for-the-badge&logo=github&logoColor=white)](https://gsanjana10.github.io/To---Do---List-Application/)

</div>

---

## 📌 Project Overview

The To-Do List Application is a lightweight and interactive web application developed using HTML5, CSS3 and JavaScript to help users organize and manage their daily activities efficiently.

The application enables users to add new tasks, mark tasks as completed and delete unwanted tasks through a clean and user-friendly interface.

This project demonstrates fundamental frontend development concepts, JavaScript DOM manipulation, event handling, client-side input validation and dynamic user interface updates without relying on external frameworks or libraries.

---

## 🚀 Key Features

### 📋 Task Management

- **Add Tasks:** Create new tasks using the input field.
- **Complete Tasks:** Mark tasks as completed by clicking on them.
- **Toggle Task Status:** Switch between completed and pending tasks.
- **Delete Tasks:** Remove unwanted tasks using the delete button.
- **Dynamic Task Rendering:** Display newly added tasks without refreshing the page.
- **Input Validation:** Prevent users from adding empty tasks.
- **Automatic Input Clearing:** Clear the input field after adding a task.

### 🎨 User Interface & Experience

- Clean and minimal user interface.
- Soft pink background with a centered task container.
- Interactive add and delete buttons.
- Visual distinction between pending and completed tasks.
- Strike-through styling for completed tasks.
- CSS Flexbox-based layout.
- Lightweight application without external dependencies.

---

## 🛠️ Technology Stack

| Category | Technologies |
|----------|-------------|
| Frontend | HTML5, CSS3, JavaScript |
| Styling | CSS Flexbox, Custom CSS |
| Application Logic | Vanilla JavaScript |
| DOM Operations | JavaScript DOM API |
| User Interaction | JavaScript Event Handling |
| Input Validation | Client-Side Validation |
| Deployment | GitHub Pages |
| Version Control | Git, GitHub |
| Development Tools | Visual Studio Code |

---

## 🏗️ Application Architecture

The application follows a lightweight client-side architecture where HTML defines the application structure, CSS handles styling and JavaScript manages user interactions and task management functionality.

```mermaid
flowchart TD
    A[User] --> B[HTML User Interface]
    B --> C[JavaScript Application Logic]
    C --> D[Input Validation]
    D --> E[DOM Manipulation]
    E --> F[Dynamic Task List]
    F --> G[Complete Task]
    F --> H[Delete Task]
    G --> I[Update User Interface]
    H --> I
```

### Architecture Components

| Component | Responsibility |
|-----------|---------------|
| HTML | Application structure and input elements |
| CSS | Layout, colors and task completion styling |
| JavaScript | Task creation, completion and deletion |
| DOM API | Dynamic creation and removal of task elements |
| Browser | Client-side application execution |

---

## 📂 Project Structure

```text
To-Do-List-Application/
│
├── index.html      # Application structure
├── style.css       # Styling and layout
├── script.js       # Task management functionality
└── README.md       # Project documentation
```

---

## ⚙️ Core Functionality

| Functionality | Implementation |
|---------------|----------------|
| Add Task | `addTask()` |
| Complete Task | `toggleTask()` |
| Delete Task | DOM `remove()` method |
| Input Validation | Conditional statements |
| Dynamic Element Creation | `document.createElement()` |
| Task Rendering | `appendChild()` |
| Completion Styling | `classList.toggle()` |
| Input Clearing | Reset input value |

---

## 🔄 Application Workflow

```mermaid
flowchart TD
    A[Open Application] --> B[Enter Task]
    B --> C[Click Add Button]
    C --> D{Input Empty?}
    D -->|Yes| E[Display Alert]
    E --> B
    D -->|No| F[Create Task Element]
    F --> G[Display Task in List]
    G --> H[Clear Input Field]
    H --> I[Manage Tasks]
    I --> J[Mark as Completed]
    I --> K[Delete Task]
    J --> L[Update Task Styling]
    K --> M[Remove Task from List]
```

---

## ⚡ Installation & Setup

### Prerequisites

- Modern web browser
- Git
- Visual Studio Code (Optional)

### 1. Clone the Repository

```bash
git clone https://github.com/gsanjana10/To---Do---List-Application.git
```

### 2. Navigate to the Project Directory

```bash
cd To---Do---List-Application
```

### 3. Open the Project

```bash
code .
```

### 4. Run the Application

- Open the project folder.
- Locate the `index.html` file.
- Open it in your web browser.

Alternatively, use the Live Server extension in Visual Studio Code.

No additional dependencies, backend server or database configuration is required.

---

## 🌐 Live Demo

<div align="center">

Explore the deployed To-Do List Application hosted on GitHub Pages.

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Launch%20Application-EC4899?style=for-the-badge&logo=github&logoColor=white)](https://gsanjana10.github.io/To---Do---List-Application/)

🔗 [Visit To-Do List Application](https://gsanjana10.github.io/To---Do---List-Application/)

</div>

---

## 💡 Technical Concepts Demonstrated

- Frontend Web Development
- HTML5 Structure
- CSS Styling and Layout
- CSS Flexbox
- Vanilla JavaScript
- DOM Manipulation
- Dynamic Element Creation
- JavaScript Event Handling
- Client-Side Input Validation
- Conditional Statements
- CSS Class Manipulation
- Dynamic User Interface Updates
- Static Website Deployment
- Git Version Control

---

## 🎯 Learning Outcomes

- Developed an interactive frontend web application using HTML, CSS and JavaScript.
- Implemented dynamic task creation, completion and deletion functionality.
- Applied JavaScript DOM manipulation and event handling techniques.
- Implemented client-side input validation.
- Designed a clean user interface using CSS and Flexbox.
- Gained practical experience in Git and GitHub version control.
- Deployed a static web application using GitHub Pages.

---

## 🔮 Future Enhancements

- Persistent task storage using Local Storage.
- Edit existing tasks.
- Task priority levels.
- Task categories and labels.
- Due dates and deadline reminders.
- Filter completed and pending tasks.
- Search functionality.
- Task completion counter.
- Dark and light theme support.
- Improved mobile responsiveness.
- Enhanced input validation and safe DOM rendering.
- Backend and database integration.
- User authentication and personalized task management.

---

## 👩‍💻 Developer

<div align="center">

### Gampala Sanjana

**Computer Science & Engineering Graduate | Aspiring Software Engineer**

Passionate about Software Engineering, Full Stack Development and building functional, reliable and user-friendly applications.

[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/gsanjana10)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gampala-sanjana/)
[![Portfolio](https://img.shields.io/badge/Portfolio-6366F1?style=for-the-badge&logo=googlechrome&logoColor=white)](https://gampala-sanjana-port-w4hp.bolt.host)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:gsanjana319@gmail.com)

---

⭐ If you find this project useful, consider giving this repository a star!

**Learn • Build • Innovate • Grow**

</div>
