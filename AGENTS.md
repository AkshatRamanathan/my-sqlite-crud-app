# AGENTS.md - Development Guide for Electrobun SQLite CRUD App

This skill describes the architecture of this Electrobun + Bun SQLite todo app. Use it when adding features, changing data model, or reasoning about where new code should live.

## Project Overview

This is an Electrobun desktop application with SQLite CRUD operations via RPC. The app displays a todo list with full create, read, update, delete functionality using a SQLite database.

## Core Concepts

- **Bun backend** (`src/bun/index.ts`):
  - Creates/owns the SQLite database (`todos.db`) under `Utils.paths.userData`.
  - Defines the `todos` table and all prepared statements (CRUD + stats, clear completed).
  - Exposes operations via typed RPC (`TodoRPC`) using `BrowserView.defineRPC`.
  - Owns business rules tied to persistence (schema, timestamps, toggle semantics).

- **Electrobun view (frontend)** (`src/mainview/index.ts` + `index.html` + `index.css`):
  - Renders the UI for listing, filtering, creating, toggling, and deleting todos.
  - Calls backend via `Electroview.defineRPC` and `electrobun.rpc!.request.<method>`.
  - Holds client-side state for: `todos: Todo[]`, `currentFilter: "all" | "active" | "completed"`
  - Responsible for DOM updates, event wiring, HTML escaping, and user interaction.

- **RPC contract** (`TodoRPC` type on both sides):
  - Single source of truth for allowed operations: `getTodos`, `addTodo`, `updateTodo`, `toggleTodo`, `deleteTodo`, `clearCompleted`, `getStats`.
  - Shapes data exchanged between backend and frontend, including stats `{ total, completed }`.

## Directory & Layering Guidelines

- **`src/bun/`** - Entry point for Bun process and Electrobun `BrowserWindow`. Owns database file path, schema creation, prepared statements, RPC handlers.
- **`src/mainview/`** - Frontend for `views://mainview/index.html`. Contains `index.html`, `index.css`, `index.ts` (all client-side logic and RPC calls).

## Build & Development Commands

### Running the App
```bash
npm start        # Start in development mode (alias: electrobun dev)
npm run dev      # Start with watch mode
```

### Building
```bash
npm run build        # Build stable release
npm run build:canary # Build canary release
```

Output goes to `build/` directory. DMG artifacts are in `artifacts/`.

### Testing
There are currently no test scripts configured. If adding tests, use:
```bash
bun test              # Run all tests
bun test <file>       # Run single test file
```

## Project Structure

```
src/
├── bun/index.ts          # Main process (desktop window, SQLite, RPC handlers)
├── mainview/index.ts     # Renderer process (UI, RPC calls)
├── mainview/index.html   # HTML template
└── mainview/index.css   # Styles
electrobun.config.ts     # Electrobun build configuration
```

## Code Style Guidelines

### TypeScript Configuration
- Strict mode enabled (`tsconfig.json`)
- Use ESNext module system with bundler resolution
- No `noEmit` - type-check only, no transpilation

### Type Definitions

**Shared types** (e.g., `Todo`, `Stats`) must be defined in both:
- `src/bun/index.ts` (backend)
- `src/mainview/index.ts` (frontend)

Example:
```typescript
type Todo = {
	id: number;
	title: string;
	completed: number;
	created_at: string;
	updated_at: string;
};
```

### Imports

**Backend (bun/index.ts):**
```typescript
import { BrowserView, BrowserWindow, Utils, type RPCSchema } from "electrobun/bun";
import Database from "bun:sqlite";
```

**Frontend (mainview/index.ts):**
```typescript
import Electrobun, { Electroview } from "electrobun/view";
```

- Use `type` keyword for type-only imports
- Order: external libraries, then internal modules

### Naming Conventions

- **Files**: kebab-case (`index.ts`, `todo-list.ts`)
- **Types/Interfaces**: PascalCase (`Todo`, `TodoRPC`)
- **Functions/variables**: camelCase (`getTodos`, `todoInput`)
- **Constants**: camelCase or UPPER_SNAKE_CASE for config
- **Database columns**: snake_case (`created_at`, `updated_at`)

### RPC Schema

Define RPC types using `RPCSchema` generic:

```typescript
type TodoRPC = {
	bun: RPCSchema<{
		requests: {
			getTodos: { params: {}; response: Todo[] };
			addTodo: { params: { title: string }; response: Todo };
		};
		messages: {};
	}>;
	webview: RPCSchema<{
		requests: {};
		messages: {};
	}>;
};
```

### Error Handling

- Use prepared statements for SQL queries
- Return appropriate response types (e.g., `{ success: boolean }`)
- Handle null/undefined values (e.g., `row.completed || 0`)

### Database Patterns

- Use prepared statements for all queries
- Use `RETURNING *` for insert/update operations
- Use SQLite's `datetime('now')` for timestamps

```typescript
const getAllTodos = db.prepare("SELECT * FROM todos ORDER BY created_at DESC");
const insertTodo = db.prepare("INSERT INTO todos (title) VALUES (?) RETURNING *");
```

### UI Patterns (Frontend)

- Type cast DOM elements explicitly:
```typescript
const todoInput = document.getElementById("new-todo") as HTMLInputElement;
```

- Use template literals for HTML generation:
```typescript
todoList.innerHTML = filtered.map(todo => `<li>${escapeHtml(todo.title)}</li>`).join("");
```

- Always escape HTML to prevent XSS:
```typescript
function escapeHtml(str: string): string {
	const div = document.createElement("div");
	div.textContent = str;
	return div.innerHTML;
}
```

- Use non-null assertions for guaranteed DOM elements:
```typescript
item.querySelector("input")!.addEventListener(...)
```

### CSS

- One CSS file per view: `src/mainview/index.css`
- Use descriptive class names: `.todo-item`, `.completed`, `.filter`

## Patterns to Prefer

- **RPC-first feature changes**
  - When introducing a new capability (e.g. "mark all as completed", "search todos"):
    1. Add/extend the `TodoRPC` request type on both backend and frontend.
    2. Implement the handler in `src/bun/index.ts` using prepared statements.
    3. Call the new RPC from `src/mainview/index.ts` and update DOM/state.

- **Backend owns persistence details**
  - Keep SQL and schema knowledge in `src/bun/index.ts`.
  - Frontend should treat todos as simple typed objects and avoid assumptions about DB internals beyond the `Todo` type.

- **Frontend owns presentation**
  - All DOM querying, rendering, and event listeners stay in `src/mainview/index.ts`.
  - Use functions like `loadTodos`, `renderTodos`, and `updateStats` as extension points.

- **Type alignment**
  - Keep `Todo` and `TodoRPC` definitions in sync across backend and frontend.
  - When adding fields (e.g. `priority`, `notes`), update:
    - DB schema and prepared statements
    - Backend `Todo` type
    - Frontend `Todo` type
    - Rendering and stats logic as appropriate

## Anti-Patterns to Avoid

- **Cross-layer leakage**
  - Do **not**: Access SQLite or file system directly from the frontend, or bypass RPC by inventing side channels.
  - All backend operations must go through the defined RPC handlers.

- **Duplicated logic**
  - Avoid duplicating filter/stat logic in multiple places.
  - Prefer single functions (`getFilteredTodos`, `updateStats`) used consistently.
  - Avoid copying SQL snippets; extend or add prepared statements in a central place.

- **Unescaped user input in DOM**
  - Always render user-provided text via `escapeHtml`.
  - Do not inject raw strings from the DB into `innerHTML` without escaping.

- **Monolithic functions**
  - If UI logic grows, split `index.ts` into small helpers (e.g. separate filter handling, stats, list rendering) under `src/mainview/`, but keep DB/RPC logic in the backend.

## Common Patterns

### Adding a New RPC Handler

1. Define the request/response types in both `bun/index.ts` and `mainview/index.ts`
2. Add handler in `bun/index.ts`:
```typescript
handlers: {
	requests: {
		myHandler: ({ params }) => { /* ... */ },
	},
}
```
3. Call from frontend:
```typescript
await electrobun.rpc!.request.myHandler({ params });
```

### Adding a New Database Column

1. Update `CREATE TABLE` in `bun/index.ts`
2. Add to `Todo` type in both files
3. Update prepared statements
4. Update RPC responses if needed

### How to Extend Safely

**Adding a new todo attribute:**
1. Modify the `todos` table in `src/bun/index.ts` (and migrations if introduced later).
2. Update prepared statements to read/write the new field.
3. Extend `Todo` types on both backend and frontend.
4. Adjust `renderTodos` and any stats/filters as needed.

**Adding a new action:**
1. Add a new request entry in `TodoRPC`.
2. Implement it in the backend RPC `handlers.requests`.
3. Call it from frontend via `electrobun.rpc!.request.<newAction>`.
4. Refresh UI via `loadTodos()` or targeted update.

## Dependencies

- `electrobun` - Desktop app framework
- `bun:sqlite` - SQLite driver (built into Bun)
- `typescript` - Type checking only (no transpilation)

## Notes

- No linting tool configured - consider adding ESLint
- No tests configured - consider adding Bun test or Vitest
- Database file stored in user data directory (`Utils.paths.userData`)
