# Task Tracker

A static practice page built while following a Git crash course: it renders a hardcoded list of tasks with a centered card layout.

## What it does

- Shows a fixed list of five tasks (`Task 1` through `Task 4` and `Task 6`) in `task-tracker/index.html`.
- Styles the list in a centered, bordered container via `task-tracker/style.css`.
- Logs `Task Tracker Running...` to the browser console from `task-tracker/script.js`.
- Nothing is interactive: there is no add, edit, complete, or delete logic, and `script.js` itself notes it "doesn't do anything".

## How it works

Plain HTML, CSS, and one JavaScript file with no build step. Open `task-tracker/index.html` in a browser; the page loads `style.css` and `script.js` directly.

## Built with

- HTML
- CSS
- Vanilla JavaScript

## Run it locally

No dependencies or install step. Open `task-tracker/index.html` in a browser, or serve the folder:

```bash
cd task-tracker
python -m http.server 8000
```

Then visit `http://localhost:8000`.

## Status and limitations

- Demo/practice project from a Git tutorial, not a working task manager.
- The task list is hardcoded in HTML; no state is stored and no JavaScript behavior exists beyond a console message.
