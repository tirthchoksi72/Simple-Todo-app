# Simple Todo App

> 📦 **Migrated from [@Tirthchoksi22](https://github.com/Tirthchoksi22/Simple-Todo-app)**: this is my own project, moved here from my original GitHub account. I lost access to that account after losing its security credentials (2FA/recovery), so I've moved all my repositories to this new account, [@tirthchoksi72](https://github.com/tirthchoksi72). The full commit history is preserved, and you can compare it with the original repo.


A full-stack todo app with a React frontend and an Express and MongoDB backend. You can create todos with a title and description, see all of them, and mark them as done.

## Features

- Create a todo with a title and description.
- See every todo.
- Mark a todo as completed.
- Server-side input validation with **Zod**.

## Tech stack

| Part | Tech |
|---|---|
| Frontend (`frontend/`) | React 18, Vite |
| Backend (`backend/`) | Node.js, Express, Mongoose, Zod, CORS |
| Database | MongoDB |

## API

| Method | Endpoint | Body | Description |
|---|---|---|---|
| POST | `/todos` | `{ "title": string, "description": string }` | Create a todo |
| GET | `/todos` | – | List all todos |
| PUT | `/completed` | `{ "id": string }` | Mark a todo as done |

Invalid input returns `411` with `{ "msg": "Not a valid Input" }`.

## Getting started

### Backend

```bash
git clone https://github.com/tirthchoksi72/Simple-Todo-app.git
cd Simple-Todo-app/backend
npm install
```

Set your own MongoDB connection string in `backend/db.js`, ideally read from an environment variable:

```js
mongoose.connect(process.env.MONGODB_URI)
```

Then start the server on port 3000:

```bash
node index.js
```

### Frontend

```bash
cd ../frontend
npm install
npm run dev
```

The frontend calls the backend at `http://localhost:3000`.

## Project structure

```
Simple-Todo-app/
├── backend/
│   ├── index.js   # Express routes
│   ├── db.js      # Mongoose connection and Todo model
│   └── types.js   # Zod schemas
└── frontend/
    └── src/
        ├── App.jsx
        └── components/
            ├── CreateTodo.jsx
            └── Todos.jsx
```
