# TaskFlow – Task Manager

A responsive task manager built with vanilla JavaScript. Create, edit, complete and delete tasks, organise them by category and due date, filter and search them, and keep everything saved in the browser with localStorage. No backend required.

**Live demo:** https://task-manager-henna-two.vercel.app/

![TaskFlow screenshot](screenshots/app.png)

## Features

- Full CRUD: create, read, update and delete tasks
- Categories (Work, Personal, Study) with colour-coded badges
- Due dates with automatic overdue highlighting
- Mark tasks complete and filter by All / Active / Completed
- Live search
- Data saved in localStorage, so tasks survive page reloads
- Animations for adding, completing and deleting tasks
- Responsive layout from small phones to desktop
- Accessibility: keyboard navigation, labelled inputs, focus styles and reduced-motion support

## Tech Stack

HTML5, CSS3 (Flexbox, custom properties, keyframe animations), JavaScript (ES6+), DOM manipulation, localStorage API

## How It Works

The `tasks` array is the single source of truth. Every change updates the array, saves it to localStorage and re-renders the list. Filters and search only change what is displayed, never the data itself.

## Run Locally

1. Clone the repository
2. Open `index.html` in your browser (or use VS Code Live Server)

## Project Structure

```
task-manager/
├── index.html
├── screenshots/
│   └── app.png
└── src/
    ├── css/style.css
    └── js/script.js
```

## What I Learned

- Managing application state with a single array and re-rendering from it
- Event delegation for dynamic lists
- Persisting data with localStorage and validating stored data
- Building accessible, responsive interfaces
- Testing edge cases and fixing bugs

## Author

**Muhammad Shahid**
GitHub: [@0xcodeghost](https://github.com/0xcodeghost)

Built as Task 2 of the Datheon Full Stack Web Development Internship.