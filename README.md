# React Task Tracker  
A beginner-friendly React application that allows users to add, complete, and delete tasks. Perfect for learning React fundamentals and practising Git/GitHub workflows.


## Features

-  ➕ Add new tasks  
- ✅  Mark tasks as complete  
-  ❌ Delete tasks  
-  💿 Persists tasks using `localStorage`  
-  📋 Modular React components  
-  🫧 Clean, simple UI with basic CSS

---

## 📸 Preview

*(Add a screenshot once you run the project)*

![App Screenshot](./screenshot.png)

---
## 📦 Tech Stack

- **React (Vite)**
- **JavaScript (ES Modules)**
- **CSS**
- **localStorage API**

---
## 📁 Project Structure


```text
react-task-tracker/
│
├── src/
│   ├── components/
│   │   ├── TaskForm.jsx
│   │   └── TaskList.jsx
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
│
├── package.json
├── README.md
└── vite.config.js
```

---

## 🛠️ Installation & Setup

### 1️ Clone the repository
```bash
git clone https://github.com/Acerosa/react-task-tracker.git
cd react-task-tracker
```
2️ Install dependencies
```
npm install
```
3️ Start the development server
```
npm run dev
```
4️ Open the app
Visit in your browser:
```
http://localhost:5173
```
--------

Usage

 Add a Task

Type into the input field and click Add.
---

 Complete a Task

Click on the task text to toggle completion.

---

 Delete a Task

Click Delete to remove the task permanently.

---

 Data Persistence

All tasks are stored automatically using the browser’s localStorage.


-------


🧩 Components Breakdown

* **`TaskForm.jsx`**
    Responsible for:
    * Accepting user input
    * Triggering the `addTask` function
    * Clearing input after submit

* **`TaskList.jsx`**
    Responsible for:
    * Displaying all tasks
    * Triggering the `toggleTask` and `deleteTask` functions

* **`App.jsx`**
    Responsible for:
    * Managing all task state
    * Syncing state with `localStorage`
    * Passing props to child components
