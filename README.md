# 🎯Simple-Planner

A single-file **Eisenhower Matrix** task planner (Urgent/Important). It runs entirely in the browser (no build step) and saves your tasks to `localStorage`.

## What it is

`index.html` renders a 2×2 matrix with four quadrants:

- **Do First** (Urgent & Important)
- **Schedule** (Not Urgent but Important)
- **Delegate** (Urgent but Not Important)
- **Eliminate** (Neither Urgent nor Important)

## Features

- **Add tasks** via modal (choose a quadrant)
- **Drag & drop** tasks between quadrants
- **Inline edit** task text (click into it)
- **Complete / uncomplete** tasks (circle checkbox)
- **Delete** tasks
- **Stats bar** with per-quadrant counts and completion rate
- **Light/Dark theme** toggle (saved)
- **Import/Export** tasks as `.json`

## How to run

- Open `index.html` in a browser (double-click it).
- Your tasks persist automatically in the same browser profile via `localStorage` (key: `eisenhowerTasks`).

## Key interactions

| Action                 | How                                             |
| ---------------------- | ----------------------------------------------- |
| Add task               | Click "+ Add Task" or any quadrant's "Add task" |
| Complete               | Click the circle checkbox                       |
| Edit                   | Click directly on task text                     |
| Move between quadrants | **Drag and drop**                               |
| Delete                 | Hover task, click ✕                             |
| Export/Import          | Top-right buttons (for backup/sharing)          |
| Dark mode              | 🌓 Theme button                                 |

## Shortcuts

- **Esc**: close the “Add Task” modal
- **Ctrl/Cmd + Enter**: open the modal (or submit it if already open)
