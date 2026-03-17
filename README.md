# Simple Todo Application

This repository contains a single frontend container implemented with React.

At the moment, the `frontend_todo_app` container is a Create React App (CRA) based UI template (including a light/dark theme toggle). The work item describes a todo app with CRUD and local persistence; however, that functionality is not yet present in the current source code.

## Repository structure

The main workspace is:

- `frontend_todo_app/`: React (Create React App) frontend container

## Running the app (frontend_todo_app)

### Prerequisites

You need a recent Node.js + npm installed.

### Install dependencies

```bash
cd frontend_todo_app
npm install
```

### Start the dev server

```bash
cd frontend_todo_app
npm start
```

By default, CRA serves the app on:

- http://localhost:3000

In this Kavia environment, the running container is available at the provided preview URL for the `frontend_todo_app` container (port `3000`).

### Run tests

```bash
cd frontend_todo_app
npm test
```

### Production build

```bash
cd frontend_todo_app
npm run build
```

This produces an optimized build in `frontend_todo_app/build/`.

## Environment variables

The React container supports the environment variables listed below (as defined by the container `.env`). In the current UI template, these variables are not actively used by the application code yet, but they are documented here for completeness and future integration.

- `REACT_APP_API_BASE`
- `REACT_APP_BACKEND_URL`
- `REACT_APP_FRONTEND_URL`
- `REACT_APP_WS_URL`
- `REACT_APP_NODE_ENV`
- `REACT_APP_NEXT_TELEMETRY_DISABLED`
- `REACT_APP_ENABLE_SOURCE_MAPS`
- `REACT_APP_PORT`
- `REACT_APP_TRUST_PROXY`
- `REACT_APP_LOG_LEVEL`
- `REACT_APP_HEALTHCHECK_PATH`
- `REACT_APP_FEATURE_FLAGS`
- `REACT_APP_EXPERIMENTS_ENABLED`

To set an environment variable locally, Create React App expects them to be present either in your shell environment or in a `.env` file, and they must be prefixed with `REACT_APP_` to be exposed to the browser build.

## Notes

If you are expecting todo CRUD (add/list/complete/delete) with local persistence, you will need to implement it in `frontend_todo_app/src/` (for example, by storing todos in `localStorage`) because the current `App.js` is still the CRA starter template.
