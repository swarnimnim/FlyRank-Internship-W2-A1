# FlyRank Internship — W3 A1: CRUD API with SQLite
A simple To-Do CRUD API built using **Python, FastAPI, and SQLite**.

## Tech Stack
* Python 3
* FastAPI
* SQLite
* Uvicorn

## Features
* Create, read, update, and delete tasks
* Persistent SQLite database
* Input validation
* Proper HTTP status codes
* Interactive Swagger UI

## How to Run
### 1. Clone the repository
```bash
git clone https://github.com/swarnimnim/FlyRank-Internship-W2-A1.git
cd FlyRank-Internship-W2-A1
```
### 2. Create and activate virtual environment
```bash
python -m venv venv
venv\Scripts\activate
```
### 3. Install dependencies
```bash
pip install fastapi uvicorn
```
### 4. Start the server
```bash
uvicorn main:app --reload
```
The API runs at:
`http://localhost:8000`

## API Endpoints

| Method | Endpoint      | Description     |
| ------ | ------------- | --------------- |
| GET    | `/`           | API information |
| GET    | `/health`     | Health check    |
| GET    | `/tasks`      | Get all tasks   |
| GET    | `/tasks/{id}` | Get a task      |
| POST   | `/tasks`      | Create a task   |
| PUT    | `/tasks/{id}` | Update a task   |
| DELETE | `/tasks/{id}` | Delete a task   |

## Status Codes

* `200` — Successful request
* `201` — Task created
* `204` — Task deleted
* `400` — Invalid input
* `404` — Task not found

## Database

This project uses **SQLite** for persistent data storage.
The database is stored locally as:

```text
tasks.db
```

The database and `tasks` table are created automatically when the application starts. Three example tasks are inserted only when the table is empty.

Unlike the previous in-memory version, tasks now **survive server restarts**.

## Example SQL Queries

```sql
SELECT * FROM tasks;
```

```sql
SELECT * FROM tasks WHERE done = 1;
```

```sql
SELECT COUNT(*) FROM tasks;
```

```sql
UPDATE tasks SET done = 1;
```

## Swagger UI

Interactive API documentation is available at:
**http://localhost:8000/docs**
Use **Try it out** to test all CRUD operations.

## Storage
`tasks.db` is generated automatically and is excluded from Git using `.gitignore`.

## Author
**Rashi Swarnim**
FlyRank Internship — W3
