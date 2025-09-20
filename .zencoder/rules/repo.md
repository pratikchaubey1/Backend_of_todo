# Repository Overview

A simple Todo REST API built with Node.js, Express, and MongoDB (Mongoose).

- **Runtime**: Node.js (CommonJS)
- **Web**: Express 5
- **DB**: MongoDB via Mongoose
- **Env**: dotenv
- **Dev**: nodemon

## Project Structure
- `Index.js` — App entry point. Loads env, JSON middleware, mounts routes under `/api/v1`, starts server, connects to DB.
- `routes/todo.js` — Todo routes (POST/GET/PUT/DELETE).
- `controller/` — Route handlers:
  - `CreateTodo.js` — Create a todo
  - `Gettodo.js` — List todos
  - `GetTodoid.js` — Get todo by id
  - `UpdateTodo.js` — Update todo
  - `DeleteTodo.js` — Delete todo
- `models/Tool.js` — Mongoose Todo model (title, description). Note: option likely should be `timestamps: true` (currently `timeseries: true`).
- `Config/database.js` — Connects to MongoDB using `MONGODB_URI`.
- `package.json` — Scripts and dependencies.

## Environment Variables (.env)
- `PORT` — Server port (defaults to 2000 if not set)
- `MONGODB_URI` — MongoDB connection string

## Running Locally
1) Install deps: `npm install`
2) Start dev server: `npm run dev`
3) Base URL: `http://localhost:<PORT>/api/v1`

## API Endpoints (base: `/api/v1`)
- POST `/Todo` — Create todo
  - Body (JSON): `{ "title": "...", "description": "..." }`
- GET `/GetTodo` — List all todos
- GET `/GetTodo/:id` — Get todo by id
- PUT `/UpdateTodo/:id` — Update title/description
  - Body (JSON): `{ "title": "...", "description": "..." }`
- DELETE `/DeleteTodo/:id` — Delete todo by id

## Notes & Tips
- Use `Content-Type: application/json` for requests with a body.
- If you see `Cannot POST /Todo`, remember routes are mounted under `/api/v1`, so the full path is `/api/v1/Todo`.
- Consider changing the model schema option to `timestamps: true` to auto-manage `createdAt`/`updatedAt`.