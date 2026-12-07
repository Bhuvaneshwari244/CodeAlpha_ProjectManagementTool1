# 📋 Project Management Tool

![CodeAlpha](https://img.shields.io/badge/Internship-CodeAlpha-blueviolet)
![Project](https://img.shields.io/badge/Project-Task%20Management-blue)
![Frontend](https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-orange)
![Backend](https://img.shields.io/badge/Backend-Node.js%20%7C%20Express.js-green)
![Status](https://img.shields.io/badge/Project-Internship%20Task-success)

A lightweight web-based **Project Management Tool** developed as part of the CodeAlpha Internship. The application helps users organize projects, create and assign tasks, track task progress, and collaborate through task comments.

It uses a Kanban-style board to display tasks across three workflow stages: **To Do, In Progress, and Done**.

---

## 📌 Project Overview

Managing multiple projects and tasks can become difficult without a structured way to organize work and monitor progress.

This Project Management Tool provides a simple interface where users can create projects, add tasks, assign them to team members, update their status, and add comments.

The application follows a frontend-and-backend architecture:

- **Frontend:** HTML, CSS, and JavaScript.
- **Backend:** Node.js and Express.js.
- **Communication:** HTTP requests using the Fetch API.
- **Data storage:** In-memory JavaScript arrays on the server.

## 🎯 Project Objectives

- Develop a simple project and task management application.
- Organize tasks using a Kanban board.
- Allow users to create and manage multiple projects.
- Support task creation and assignment.
- Track task progress through different workflow stages.
- Enable comments on individual tasks.
- Understand frontend and backend communication.
- Practice building REST-style API endpoints using Express.js.

## ✨ Key Features

### 1. User Login Interface

The application provides a username input to enter the project management interface.

- Enter a username.
- Display a welcome message.
- Access project creation and selection controls.

**Concepts involved:** HTML forms, DOM manipulation, JavaScript variables, and event handling.

*Note: The current implementation uses a simplified username-based interface, not secure account authentication.*

### 2. Project Creation

Users can create projects by entering a project name.

- Enter a project name.
- Submit the project to the backend.
- Retrieve the updated project list.
- Select a project to view its tasks.

### 3. Task Creation

Users can add tasks to the selected project.

Each task includes:

- Task title
- Assigned person
- Current status
- Comments

New tasks are initially placed in the **To Do** stage.

### 4. Task Assignment

Tasks can be assigned to a team member by entering their name.

This makes it easier to identify responsibility for individual tasks.

### 5. Kanban Board

The application displays tasks in a three-column Kanban board.

| Column | Description |
|---|---|
| To Do | Tasks that have not yet started |
| In Progress | Tasks currently being worked on |
| Done | Tasks that have been completed |

### 6. Task Status Management

Users can update task progress using the available buttons.

- **Start:** Moves a task to In Progress.
- **Done:** Moves a task to Done.

The board is refreshed after a task's status is updated.

### 7. Task Comments

Users can add comments to individual tasks.

- Select the Comment button.
- Enter a comment.
- Submit the comment.
- View the comment under the corresponding task.

Comments include the username and comment text.

### 8. Dynamic Board Updates

The application retrieves project information from the backend and dynamically displays tasks in their corresponding columns.

This helps keep the board updated after creating tasks, moving tasks, or adding comments.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Defines the application structure |
| CSS3 | Provides layout, styling, and visual design |
| JavaScript | Implements frontend functionality and interactions |
| Node.js | Runs the backend JavaScript application |
| Express.js | Creates HTTP routes and handles API requests |
| Fetch API | Connects the frontend with backend endpoints |
| CORS | Enables cross-origin resource sharing |
| Body-parser | Parses JSON request bodies |

## 🧠 Concepts Explained

### 1. Project Management

Project management is the process of planning, organizing, assigning, and tracking activities required to complete a project.

**Application in this project:** Organizing tasks under individual projects and monitoring their progress.

### 2. Kanban Board

A Kanban board is a visual task management system that represents work using columns.

A typical workflow is:

```text
+----------+       +-------------+       +----------+
|  TO DO   | ----> | IN PROGRESS | ----> |   DONE   |
+----------+       +-------------+       +----------+
```

**Benefits:**
- Makes task progress visible.
- Helps organize work.
- Identifies pending activities.
- Supports workflow tracking.

### 3. DOM Manipulation

The Document Object Model (DOM) represents an HTML document as a tree of objects.

JavaScript can access and modify these objects dynamically.

Example:

```javascript
document.getElementById("currentUser").innerText = currentUser;
```

**Application in this project:** Displaying the username, showing or hiding sections, and dynamically rendering task cards.

### 4. Event Handling

Event handling allows JavaScript to respond to user actions such as clicking buttons or changing selections.

Example:

```html
<button onclick="createProject()">Create Project</button>
```

**Application in this project:** Triggering project creation, task creation, status changes, and comments.

### 5. Fetch API

The Fetch API allows JavaScript to make HTTP requests to a backend server.

Example:

```javascript
fetch("http://localhost:3000/projects")
    .then(response => response.json())
    .then(data => console.log(data));
```

**Application in this project:** Retrieving project information and sending task-related requests to the Express backend.

### 6. REST API Concepts

REST-style APIs allow frontend applications to communicate with backend services using HTTP methods.

| HTTP Method | Purpose | Project Example |
|---|---|---|
| GET | Retrieve information | Get all projects |
| POST | Create information | Create project or task |
| PUT | Update information | Move a task to another status |

### 7. Node.js

Node.js is a JavaScript runtime that allows JavaScript to execute outside a web browser.

**Application in this project:** Running the backend server and managing incoming HTTP requests.

### 8. Express.js

Express.js is a lightweight web framework for Node.js used to create APIs and handle HTTP routes.

Example:

```javascript
app.get('/projects', (req, res) => {
    res.json(projects);
});
```

**Application in this project:** Defining endpoints for projects, tasks, comments, and task status updates.

### 9. In-Memory Data Storage

In-memory storage keeps data in variables while the server is running.

Example:

```javascript
let users = [];
let projects = [];
```

**Application in this project:** Maintaining project and task information using JavaScript arrays.

**Important limitation:** The current implementation uses in-memory arrays rather than a persistent database. Data is lost when the server restarts.

---

## 🏗️ Application Architecture

```text
              USER
               |
               v
        HTML / CSS / JS
               |
               v
          FETCH API
               |
               v
       NODE.JS + EXPRESS
               |
        +------+------+
        |             |
        v             v
     PROJECTS        TASKS
        |             |
        |       +-----+------+
        |       |            |
        v       v            v
      CREATE  ASSIGN       COMMENTS
        |       |            |
        +-------+------------+
                |
                v
          TASK STATUS
                |
        +-------+--------+
        |        |       |
        v        v       v
      TO DO  IN PROGRESS DONE
```

## 📂 Repository Structure

```text
CodeAlpha_ProjectManagementTool1/
│
├── index.html
│   └── Frontend interface, CSS styling, and JavaScript functionality
│
├── server.js
│   └── Express backend and API endpoints
│
├── package.json
│   └── Node.js project configuration and dependencies
│
├── package-lock.json
│   └── Dependency version information
│
└── .gitignore
    └── Files and folders excluded from Git tracking
```

## 🚀 Getting Started

### Prerequisites

Install the following before running the project:

- Node.js
- npm
- A web browser
- Visual Studio Code (recommended)

### 1. Clone the Repository

```bash
git clone https://github.com/Bhuvaneshwari244/CodeAlpha_ProjectManagementTool1.git
```

### 2. Navigate to the Project Directory

```bash
cd CodeAlpha_ProjectManagementTool1
```

### 3. Install Dependencies

```bash
npm install
```

The project uses the following backend dependencies:

- Express
- CORS
- Body-parser

### 4. Start the Backend Server

```bash
node server.js
```

The server runs at:

```text
http://localhost:3000
```

### 5. Open the Application

Open the following address in your browser:

```text
http://localhost:3000
```

The Express application serves the static frontend files from the project directory.

### 6. Try the Application

1. Enter a username and click Login.
2. Enter a project name and click Create Project.
3. Select the created project.
4. Enter a task title and assignee.
5. Click Add Task.
6. Move tasks using Start or Done.
7. Add comments to individual tasks.

---

## 📡 Backend API Endpoints

The Express server implements the following routes:

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Registers a username in the in-memory user list |
| POST | `/projects` | Creates a new project |
| GET | `/projects` | Retrieves all projects |
| POST | `/projects/:projectId/tasks` | Creates a task in a project |
| POST | `/projects/:projectId/tasks/:taskId/comments` | Adds a comment to a task |
| PUT | `/projects/:projectId/tasks/:taskId/move` | Updates a task's status |

### Example: Create a Project

```javascript
fetch("http://localhost:3000/projects", {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        name: "Website Development"
    })
});
```

### Example: Create a Task

```javascript
fetch(`http://localhost:3000/projects/${projectId}/tasks`, {
    method: "POST",
    headers: {
        "Content-Type": "application/json"
    },
    body: JSON.stringify({
        title: "Design Homepage",
        assignee: "Team Member"
    })
});
```

### Example: Update Task Status

```javascript
fetch(
    `http://localhost:3000/projects/${projectId}/tasks/${taskId}/move`,
    {
        method: "PUT",
        headers: {
            "Content-Type": "application/json"
        },
        body: JSON.stringify({
            status: "In Progress"
        })
    }
);
```

---

## ⚠️ Current Implementation Notes

The repository contains a working foundation for a basic project and task management workflow. A few implementation limitations are important to understand:

- User entry is a simplified username-based interface, not secure authentication.
- The backend stores users and projects in memory.
- Project and task data will not persist after restarting the server.
- The current frontend communicates with the backend at `http://localhost:3000`.
- The project does not currently include a database integration.
- The package configuration does not define a dedicated development or test script; the documented startup command is `node server.js`.

These limitations provide opportunities for future development.

## 🔮 Future Enhancements

Potential improvements include:

- Integrate MongoDB or PostgreSQL for persistent storage.
- Implement secure user authentication and authorization.
- Add task priorities and due dates.
- Support editing and deleting projects and tasks.
- Add drag-and-drop task movement.
- Introduce project-specific team members and permissions.
- Add task search and filtering.
- Include progress dashboards and project analytics.
- Improve input validation and error handling.
- Add automated testing.

## 🎓 Learning Outcomes

Through this project, I gained practical exposure to:

- Frontend development using HTML, CSS, and JavaScript.
- Backend development using Node.js and Express.js.
- DOM manipulation and JavaScript event handling.
- Creating and consuming REST-style API endpoints.
- Sending HTTP requests using the Fetch API.
- Working with JSON request and response data.
- Building a Kanban-style task management interface.
- Organizing projects and tracking task status.
- Understanding client-server communication.
- Managing application data using JavaScript arrays.

## 🏢 Internship Information

- **Organization:** CodeAlpha
- **Internship Domain:** Frontend Development
- **Project:** Project Management Tool
- **Project Type:** Web Development
- **Technologies:** HTML5, CSS3, JavaScript, Node.js, Express.js

## 👩‍💻 Author

**Bhuvaneshwari Rebba**

GitHub: [Bhuvaneshwari244](https://github.com/Bhuvaneshwari244)

## 📜 License

This repository currently specifies the ISC License in its `package.json`.

---

⭐ If you find this project useful, feel free to explore the repository and follow its development.
