# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A to-do list (add, tick, delete, filter by All/Active/Done) in one file, `index.html`, with its CSS and JavaScript inline. The single file is a requirement: don't split it up.

The owner is a beginner learning JavaScript from this code. Keep the plain-language comments that explain why, prefer simple constructs over clever ones, and explain how changes to the JavaScript work.

## Commands

There is no build step, linter, test suite or dependency to install. To run the app:

```
open index.html
```

To check the starting page without a visible browser, print its DOM after the JavaScript has run:

```
"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless --disable-gpu --user-data-dir="$(mktemp -d)" --dump-dom "file://$PWD/index.html"
```

This uses an empty profile, so it only ever shows the empty list. Checking adding, ticking, filtering or persistence needs a browser that can be clicked and reloaded.

## Architecture

The script is organized as numbered `STEP 1` to `STEP 7` comment sections. Keep the numbering consistent.

- **The `tasks` array is the source of truth; the page is a drawing of it.** Each task is `{ id, text, done }`. Every change follows the same order: change `tasks`, call `saveTasks()`, call `render()`. Never edit the list's DOM directly.
- **`render()` is the only function that draws.** It rebuilds every row from scratch and also sets the highlighted filter and the empty-list message. Because the rows are replaced, keyboard focus is lost on each redraw; `toggleTask()` puts it back on the checkbox.
- **Filters** are linked by name: each button's `data-filter` value is copied to `currentFilter`, which `getVisibleTasks()` checks. A new filter needs a button and a branch there; without the branch, it silently shows all tasks. The name is also used in the "No ... tasks." message.
- **Storage** is one `localStorage` entry, `todo-list-tasks`, holding the array as JSON. Renaming the key or changing the shape of a task affects tasks users have already saved.

## Behavior to preserve

- Task text is inserted with `textContent`, never `innerHTML`, so typed HTML shows as plain text and can't run.
- Tasks are found by `id`, not by position or text, because the visible list may be filtered and texts can repeat.
- Missing or damaged saved data gives an empty list instead of an error.
- Blank tasks are ignored.
- Adding a task while on Done switches to All, so the new task is visible.
- Only tasks are saved. The filter goes back to All on refresh.
