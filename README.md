# FlyRank Internship — W2 A1: CRUD API
A simple **To-Do CRUD API** built using **Python + FastAPI**. It supports creating, reading, updating, and deleting tasks using an in-memory list.
## Tech Stack
* Python 3
* FastAPI
* Uvicorn
* Pydantic

## Features
* Full CRUD operations
* Input validation
* Proper HTTP status codes
* Interactive Swagger UI
* In-memory data storage

## How to Run
### 1. Clone the repository

```bash
git clone https://github.com/swarnimnim/FlyRank-Internship-W2-A1.git
cd FlyRank-Internship-W2-A1
```

### 2. Create & activate virtual environment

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

API: `http://localhost:8000`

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

## Example

**POST `/tasks`**
```json
{
  "title": "Buy milk"
}
```

Response:
```json
{
  "id": 4,
  "title": "Buy milk",
  "done": false
}
```

## Swagger UI
FastAPI automatically provides interactive documentation at:
**http://localhost:8000/docs**
Use **Try it out** to test the complete CRUD cycle.

## curl Example
```bash
curl -i http://localhost:8000/tasks/1
```
Example response:
```text
HTTP/1.1 200 OK
```

## Storage
Tasks are stored in an **in-memory Python list**, so all data is reset when the server restarts. No database is used.

## Author
**Rashi Swarnim**
FlyRank Internship — W2 A1
