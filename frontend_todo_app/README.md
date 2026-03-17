# Frontend Todo App (React)

This container (`frontend_todo_app`) is a React application built with Create React App.

At the moment, the UI is a starter template that includes a light/dark theme toggle and basic responsive styling. The broader work item mentions a todo app with CRUD and local persistence, but that functionality is not implemented in the current source code yet.

## Tech stack

The container uses:

- React (via `react-scripts`)
- Vanilla CSS (`src/App.css`, `src/index.css`)

## Getting started

### Prerequisites

You need a recent Node.js + npm installed.

### Install

From this folder:

```bash
npm install
```

### Run (development)

```bash
npm start
```

This starts the development server. By default, the app will be available at:

- http://localhost:3000

If you are running inside the Kavia workspace, the preview is served from the `frontend_todo_app` container on port `3000`.

### Test

```bash
npm test
```

Note: Create React App runs tests in watch mode by default.

### Build

```bash
npm run build
```

This builds the production bundle into `build/`.

## Environment variables

The following environment variables are defined for this container (from its `.env`). Create React App only exposes environment variables to the browser build when they start with `REACT_APP_`.

In the current code, these values are not actively consumed yet, but they are available for future integration.

### URLs and API configuration

- `REACT_APP_API_BASE`: Base URL for an API (if the frontend is later connected to one).
- `REACT_APP_BACKEND_URL`: Backend service URL (not currently used; this app currently has no backend).
- `REACT_APP_FRONTEND_URL`: Public frontend URL (useful for building absolute links).
- `REACT_APP_WS_URL`: WebSocket URL (not currently used).

### Runtime and build behavior

- `REACT_APP_NODE_ENV`: Environment indicator for the app build/runtime.
- `REACT_APP_ENABLE_SOURCE_MAPS`: Controls source map behavior in builds.
- `REACT_APP_PORT`: Port configuration (CRA typically uses `PORT`, but this variable is still documented because it exists in the container env list).
- `REACT_APP_NEXT_TELEMETRY_DISABLED`: Present for completeness; not typically relevant to CRA.

### Proxy, logging, and operational flags

- `REACT_APP_TRUST_PROXY`
- `REACT_APP_LOG_LEVEL`
- `REACT_APP_HEALTHCHECK_PATH`
- `REACT_APP_FEATURE_FLAGS`
- `REACT_APP_EXPERIMENTS_ENABLED`

## Where to change the UI

The main entry points are:

- `src/App.js`: Current UI template (theme toggle and starter content)
- `src/App.css`: Theme variables and component styling
- `src/index.js`: React root

## Notes on the todo requirements

If you are implementing the todo requirements, a typical approach for “local persistence in browser (no backend)” is to store the todo list in `localStorage` and load it with `useEffect` on startup. When that is implemented, update this README to describe the supported actions (add/list/complete/delete) and persistence behavior.
