# AGENTS.md - Development Guide for Electrobun SQLite CRUD App

## Project Overview

This is an Electrobun desktop application with SQLite CRUD operations via RPC. The app displays a todo list with full create, read, update, delete functionality using a SQLite database.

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

**Shared types** (e.g., `Todo`, `Stats`) should be defined in both:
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

## Dependencies

- `electrobun` - Desktop app framework
- `bun:sqlite` - SQLite driver (built into Bun)
- `typescript` - Type checking only (no transpilation)

## Notes

- No linting tool configured - consider adding ESLint
- No tests configured - consider adding Bun test or Vitest
- Database file stored in user data directory (`Utils.paths.userData`)
