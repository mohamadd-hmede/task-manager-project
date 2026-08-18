# Task Manager (V5) – RTK Query & Routing

## Overview

the Task Manager app wired to a real local API using RTK Query.
Adds multi-page routing, server state management, caching, and loading/error handling
on top of the accessible UI built in V4.

## Skills Practised

- RTK Query (`createApi`, `fetchBaseQuery`, queries, mutations)
- Redux store setup (`configureStore`, `Provider`)
- Auto-generated hooks (`useGetTasksQuery`, `useAddTaskMutation`, etc.)
- Cache invalidation (`providesTags` / `invalidatesTags`)
- Loading and error states (`isLoading`, `isError`)
- Client-side routing (React Router v6 — `Routes`, `Route`, `Link`, `useParams`)

## What Changed From Exercise 3

| Before (Exercise 3)           | After (Project)                                  |
| ----------------------------- | ------------------------------------------------ |
| State in Context + useReducer | Server state managed by RTK Query                |
| Hardcoded starter tasks       | Tasks fetched from a real local API              |
| Single page                   | Two pages: list (`/`) and detail (`/tasks/:id`)  |
| No loading/error UI           | Loading spinner and error message on fetch       |
| Mutations updated local state | Mutations send HTTP requests (POST/PATCH/DELETE) |

## Stack

- **Frontend:** React 19, TypeScript, Vite
- **State / API:** Redux Toolkit, RTK Query
- **Routing:** React Router v6
- **Styling:** Tailwind CSS v4, Radix UI
- **Fake API:** json-server (watches `db.json` on port 3001)

## Pages

| Path         | Page        | Description                                       |
| ------------ | ----------- | ------------------------------------------------- |
| `/`          | Task List   | Shows all tasks, add/edit/delete, filter and sort |
| `/tasks/:id` | Task Detail | Shows a single task's full details                |

## Getting Started

Install dependencies:

```bash
npm install

Run both servers in separate terminals:
# Terminal 1 — React app
npm run dev
# Terminal 2 — json-server API (port 3001)
npm run server

json-server exposes a full REST API from db.json:
Method	Endpoint	Description
GET	/tasks	Fetch all tasks
GET	/tasks/:id	Fetch one task
POST	/tasks	Add a new task
PATCH	/tasks/:id	Edit a task
DELETE	/tasks/:id	Delete a task
Project Structure
src/
├── store/
│   ├── store.ts          # Redux store configuration
│   └── tasksApi.ts       # RTK Query API slice
├── pages/
│   ├── TaskListPage.tsx  # Route: /
│   └── TaskDetailPage.tsx # Route: /tasks/:id
├── components/           # Reusable UI components
├── types/                # TypeScript types
└── App.tsx               # Router (Routes + Route)
db.json                   # json-server data file
```

---

## 📄 License

This was developed for educational and internship purposes.

