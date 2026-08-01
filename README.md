# Focus Flow

A minimal Pomodoro timer app for staying focused and tracking productivity.

## Features

- **Pomodoro timer** — 25 min focus, 5 min short break, 15 min long break
- **Task tracking** — Add tasks, select active task, count sessions per task
- **Streak counter** — Track consecutive days of completed focus sessions
- **Session count** — See how many focus sessions you've completed today
- **Persistent state** — Progress saves to local storage automatically
- **Dark and light modes** — Adapts to your system preferences

## How to use

1. Open `index.html` in your browser
2. Add a task in the Tasks section
3. Click the task to select it
4. Click **Start** to begin a 25-minute focus session
5. When time's up, a chime plays and the app switches to a break timer
6. After 4 focus sessions, you get a longer 15-minute break

## How it works

All your data (tasks, session count, streak) is stored in your browser's local storage. Nothing is sent to a server — everything stays on your device.
