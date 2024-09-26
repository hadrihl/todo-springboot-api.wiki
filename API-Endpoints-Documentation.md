# Task Management API Documentation

This documentation describes the endpoints for the Task Management API, which is designed to handle tasks within a system. Each endpoint is part of the `/api/tasks` base URL and performs CRUD (Create, Read, Update, Delete) operations on tasks.

---

## 1. Get All Tasks

- **Endpoint**: `/api/tasks`
- **Method**: `GET`
- **Description**: Fetches a list of all tasks.
- **Response**:
  - `200 OK`: Returns a list of tasks.
  - `404 NOT FOUND`: No tasks found.
  
### Example Response:
```json
[
  {
    "id": 1,
    "title": "Task One",
    "description": "First task",
    "priority": "HIGH",
    "completed": false
  },
  {
    "id": 2,
    "title": "Task Two",
    "description": "Second task",
    "priority": "LOW",
    "completed": true
  }
]
