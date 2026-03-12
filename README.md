# 📋 Kanban Task Manager — Angular 17

A fully-featured, frontend-only Kanban board built with **Angular 17**, **Angular CDK Drag & Drop**, and **Angular Material**.

---

## ✨ Features

| Module | Features |
|---|---|
| **Task Management** | Create / edit / delete tasks with title, description, priority, tags, and column assignment |
| **Drag & Drop** | Move tasks across columns or reorder within a column via `CdkDragDrop` |
| **Column Management** | Add, rename, and delete columns dynamically |
| **LocalStorage** | All tasks and columns persist automatically on page refresh |
| **Notifications** | Angular Material SnackBar toasts on every create / update / delete |
| **Search** | Real-time search across all columns by title, description, or tags |
| **Progress tracking** | Live completion % progress bar in the header |

---

## 🚀 Quick Start

### Prerequisites
- **Node.js** ≥ 18 (check with `node -v`)
- **npm** ≥ 9

### 1 — Install dependencies
```bash
npm install
```

### 2 — Start dev server
```bash
npm start
# or
npx ng serve
```

Open **http://localhost:4200** in your browser.

### 3 — Production build
```bash
npm run build
# Output in dist/kanban-task-manager/
```

---

## 🏗️ Project Structure

```
src/
├── app/
│   ├── models/
│   │   └── task.model.ts          # Task & Column interfaces
│   ├── services/
│   │   └── kanban.service.ts      # State management + localStorage
│   ├── board/
│   │   └── board.component.ts     # Main Kanban board UI + DnD
│   ├── task-dialog/
│   │   └── task-dialog.component.ts  # Create/Edit task dialog
│   ├── confirm-dialog/
│   │   └── confirm-dialog.component.ts  # Delete confirmation dialog
│   ├── app.component.ts           # Root component
│   └── app.config.ts              # Standalone app providers
├── styles.scss                    # Global styles + Angular Material theme
└── index.html
```

---

## 🧩 Key Technical Decisions

### Angular 17 Standalone Components
All components use `standalone: true` — no `NgModule` needed.

### Signals for state
`KanbanService` uses Angular 17 **Signals** (`signal()`, `computed()`) for reactive state — no RxJS Subject boilerplate.

### CDK Drag & Drop
`CdkDropList` with `cdkDropListConnectedTo` wires all columns together so cards can move freely between any two columns.

### LocalStorage persistence
Every state mutation calls `persist()` — serialising the entire board to `localStorage` under key `kanban_board_v2`.

---

## 📦 Dependencies

| Package | Purpose |
|---|---|
| `@angular/cdk` | Drag & Drop, keyboard handling |
| `@angular/material` | UI components (Dialog, Snackbar, Form fields, Menus, etc.) |
| `@angular/forms` | Reactive forms in task dialog |

---

## 🗺️ Week-wise Module Map

| Weeks | Module | Files |
|---|---|---|
| 1–2 | Task Management | `task.model.ts`, `kanban.service.ts`, `task-dialog.component.ts` |
| 3–4 | Drag & Drop + Column Mgmt | `board.component.ts` (DnD + column CRUD) |
| 5–6 | LocalStorage + Notifications | `kanban.service.ts#persist()`, `board.component.ts#notify()` |
| 7–8 | Testing & Docs | This README + `tsconfig.spec.json` |

---

## 🎨 Design

- **Font**: Syne (headings) + DM Mono (badges/dates)
- **Theme**: Dark mode with Angular Material custom dark palette
- **Accent colours**: Indigo · Sky · Amber · Green per column
- **Priority indicators**: Coloured left stripe + badge (Low=green, Medium=amber, High=red)
