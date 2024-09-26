# Task Management (ToDo) API Documentation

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
```

## 2. Get Task By ID

- **Endpoint**: `/api/tasks/{id}`
- **Method**: `GET`
- **Description**: Retrieves details of a specific task by its ID.
- **Path Parameter**:
  - `id`: ID of the task (required).
- **Response**:
  - `200 OK`: Returns the task details.
  - `404 NOT FOUND`: Task with the given ID does not exist.
  
### Example Response:
```json
{
  "id": 1,
  "title": "Task One",
  "description": "First task",
  "priority": "HIGH",
  "completed": false
}
```

## 3. Create a Task

- **Endpoint**: `/api/tasks`
- **Method**: `POST`
- **Description**: Creates a new task.
- **Request Body**:
```json
{
  "title": "Task Three",
  "description": "Third task",
  "priority": "MEDIUM",
  "completed": false
}
```
- **Response**:
  - `201 CREATED`: Task successfully created. 
  - `404 NOT FOUND`: Could not create the task.

```json
{
  "id": 3,
  "title": "Task Three",
  "description": "Third task",
  "priority": "MEDIUM",
  "completed": false
}
```

## 4. Update Task By ID

- **Endpoint**: `/api/tasks/{id}`
- **Method**: `PUT`
- **Description**: Updates an existing task by its ID.
- **Path Parameter**:
  - `id`: ID of the task to update (required).
- **Request Body**:
```json
{
  "title": "Updated Task Title",
  "description": "Updated task description",
  "priority": "HIGH",
  "completed": true
}
```

- **Response**:
  - `201 CREATED`: Task successfully created. 
  - `404 NOT FOUND`: Could not create the task.

```json
{
  "id": 1,
  "title": "Updated Task Title",
  "description": "Updated task description",
  "priority": "HIGH",
  "completed": true
}

```



