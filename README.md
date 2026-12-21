# Task Manager
A small, responsive task manager you can run in the browser. Add tasks, mark them complete, filter the list, and keep everything after a refresh. No build step and no server required.
## Features
- Add and delete tasks
- Mark tasks complete with a checkbox
- Live counts for total, pending, and completed tasks
- Filters for All, Pending, and Completed
- Tasks saved in the browser with Local Storage
- Layout that works on desktop and mobile
## Tech stack
- HTML
- CSS
- Vanilla JavaScript
## Getting started
1. Clone the repository:
```bash
git clone https://github.com/YOUR_USERNAME/TaskManger.git
cd TaskManger
```
2. Open `index.html` in your browser.
You can double-click the file, or use a local server if you prefer (for example the Live Server extension in VS Code).
## Project structure
```text
TaskManger/
├── index.html    # Page structure
├── styles.css    # Layout and styling
├── script.js     # Task behavior and Local Storage
└── README.md
```
`index.html` names the pieces of the page. `styles.css` styles those pieces by class. `script.js` finds them by `id`, updates the task list, and saves it in Local Storage.
## How tasks are stored
Each task is an object:
```js
{
  id: "unique-id",
  text: "Buy groceries",
  completed: false
}
```
The list is saved under the key `task-manager-tasks`. Data stays in that browser on that device. Clearing site data, or opening the app from a different address (for example a local file versus `localhost`), starts a separate list.
## Browser support
Works in current versions of Chrome, Edge, Firefox, and Safari.
