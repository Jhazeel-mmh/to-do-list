# To-Do List

A task manager written in vanilla JavaScript, with no framework, bundled with webpack. Tasks are saved in the browser's `localStorage`, so they are still there after you close the tab.

**Live demo:** https://jhazeel-mmh.github.io/to-do-list/

## Features

- Create, edit, complete and delete tasks
- Each task has **notes**, a **priority**, a **due date** and a **category**
- The **category navigation** is built from the categories you use, and the category field suggests existing ones as you type (`<datalist>`)
- Everything is saved to `localStorage` and loaded back when the page opens

## How the code is organized

I split the code into ES modules so that each part has one job:

```
src/
├── index.js                          # entry point
└── modules/
    ├── todo.js                       # Todo class (validates dates with a setter)
    ├── createTodo.js                 # factory that builds Todo objects
    ├── storageController.js          # list state + localStorage persistence
    ├── DOMController.js              # rendering and event handling
    └── DOMManipulationFunctions.js   # small $, $$, c$ DOM helpers
```

State (`StorageController`) is kept separate from rendering (`DOMController`), so the logic does not depend on the DOM.

## Run it locally

```bash
git clone https://github.com/Jhazeel-mmh/to-do-list.git
cd to-do-list
npm install
npm run dev      # webpack dev server
npm run build    # production build in dist/
```

The webpack config is split into `common`, `dev` and `prod` files with `webpack-merge`. A project from [The Odin Project](https://www.theodinproject.com/lessons/node-path-javascript-todo-list).
