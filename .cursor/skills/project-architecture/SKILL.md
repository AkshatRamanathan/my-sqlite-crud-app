---
name: project-architecture
description: Describes the architecture of this Electrobun + Bun SQLite todo app, including backend RPC handlers, frontend view logic, and layering rules. Use when adding features, changing data model, or reasoning about where new code should live.
---

# Project Architecture

## When to Use

Use this skill when:
- Adding or changing todo features (fields, filters, stats, bulk actions)
- Modifying how the SQLite DB is accessed or structured
- Adjusting RPC calls between Bun backend and Electrobun view
- Deciding where to put new logic (backend vs frontend)

## Core Concepts

- **Bun backend** (`src/bun/index.ts`):
  - Creates/owns the SQLite database (`todos.db`) under `Utils.paths.userData`.
  - Defines the `todos` table and all prepared statements (CRUD + stats, clear completed).
  - Exposes operations via typed RPC (`TodoRPC`) using `BrowserView.defineRPC`.
  - Owns business rules tied to persistence (schema, timestamps, toggle semantics).

- **Electrobun view (frontend)** (`src/mainview/index.ts` + `index.html` + `index.css`):
  - Renders the UI for listing, filtering, creating, toggling, and deleting todos.
  - Calls backend via `Electroview.defineRPC` and `electrobun.rpc!.request.<method>`.
  - Holds client-side state for:
    - `todos: Todo[]`
    - `currentFilter: "all" | "active" | "completed"`
  - Responsible for DOM updates, event wiring, HTML escaping, and user interaction.

- **RPC contract** (`TodoRPC` type on both sides):
  - Single source of truth for allowed operations:
    - `getTodos`, `addTodo`, `updateTodo`, `toggleTodo`, `deleteTodo`, `clearCompleted`, `getStats`.
  - Shapes the data exchanged between backend and frontend, including stats `{ total, completed }`.

## Directory & Layering Guidelines

- **`src/bun/`**
  - Entry point for the Bun process and Electrobun `BrowserWindow`.
  - Owns:
    - Database file path and lifecycle.
    - Schema creation and migrations.
    - Prepared statements and transactional logic.
    - RPC handlers implementation.
  - New backend-only utilities (e.g. DB helpers, migrations) should live under this folder.

- **`src/mainview/`**
  - Frontend for the `views://mainview/index.html` view.
  - Contains:
    - `index.html`: Static layout and root elements.
    - `index.css`: Visual styling.
    - `index.ts`: All client-side logic and RPC calls.
  - New UI elements/features (buttons, filters, views) should be added here.

## Patterns to Prefer

- **RPC-first feature changes**
  - When introducing a new capability (e.g. “mark all as completed”, “search todos”):
    1. Add/extend the `TodoRPC` request type on both backend and frontend.
    2. Implement the handler in `src/bun/index.ts` using prepared statements.
    3. Call the new RPC from `src/mainview/index.ts` and update DOM/state.

- **Backend owns persistence details**
  - Keep SQL and schema knowledge in `src/bun/index.ts`.
  - Frontend should treat todos as simple typed objects and avoid assumptions about DB internals beyond the `Todo` type.

- **Frontend owns presentation**
  - All DOM querying, rendering, and event listeners stay in `src/mainview/index.ts`.
  - Use functions like `loadTodos`, `renderTodos`, and `updateStats` as extension points:
    - Prefer extending these over creating parallel rendering paths.

- **Type alignment**
  - Keep `Todo` and `TodoRPC` definitions in sync across backend and frontend.
  - When adding fields (e.g. `priority`, `notes`), update:
    - DB schema and prepared statements
    - Backend `Todo` type
    - Frontend `Todo` type
    - Rendering and stats logic as appropriate

## Anti-Patterns to Avoid

- **Cross-layer leakage**
  - Do **not**:
    - Access SQLite or file system directly from the frontend.
    - Bypass RPC by inventing side channels.
  - All backend operations must go through the defined RPC handlers.

- **Duplicated logic**
  - Avoid duplicating filter/stat logic in multiple places.
    - Prefer single functions (`getFilteredTodos`, `updateStats`) used consistently.
  - Avoid copying SQL snippets; extend or add prepared statements in a central place.

- **Unescaped user input in DOM**
  - Always render user-provided text via `escapeHtml` (as already done for todo titles).
  - Do not inject raw strings from the DB into `innerHTML` without escaping.

- **Monolithic functions**
  - If UI logic grows, split `index.ts` into small helpers (e.g. separate filter handling, stats, list rendering) under `src/mainview/`, but keep DB/RPC logic in the backend.

## How to Extend Safely

- **Adding a new todo attribute**
  1. Modify the `todos` table in `src/bun/index.ts` (and migrations if introduced later).
  2. Update prepared statements to read/write the new field.
  3. Extend `Todo` types on both backend and frontend.
  4. Adjust `renderTodos` and any stats/filters as needed.

- **Adding a new action**
  1. Add a new request entry in `TodoRPC`.
  2. Implement it in the backend RPC `handlers.requests`.
  3. Call it from frontend via `electrobun.rpc!.request.<newAction>`.
  4. Refresh UI via `loadTodos()` or targeted update.
