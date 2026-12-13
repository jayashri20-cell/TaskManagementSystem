# Task Management System

## Project Description
The Task Management System is a RESTful API developed using Node.js, Express.js, and MongoDB. It helps users create, view, update, delete, search, filter, and manage tasks efficiently.

## Features
- Create new tasks
- View all tasks
- View a single task by ID
- Update existing tasks
- Delete tasks
- Search tasks by title or description
- Filter tasks by status and priority
- Sort tasks by creation date
- Pagination support
- Task statistics
- Input validation and error handling

## Technologies Used
- Node.js
- Express.js
- MongoDB
- Mongoose
- Postman
- Git & GitHub
- dotenv
- Nodemon

## Project Structure
```text
TaskManagementSystem/
│
├── config/
│   └── db.js
├── controllers/
│   └── taskController.js
├── middleware/
│   └── errorMiddleware.js
├── models/
│   └── Task.js
├── routes/
│   └── taskRoutes.js
│
├── .env
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/jayashri20-cell/TaskManagementSystem.git
```

2. Navigate to the project folder:

```bash
cd TaskManagementSystem
```

3. Install dependencies:

```bash
npm install
```

4. Create a `.env` file in the root folder:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

5. Start the development server:

```bash
npm run dev
```

The server will run at:

`http://localhost:5000`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/tasks` | Create a task |
| GET | `/api/tasks` | Get all tasks |
| GET | `/api/tasks/:id` | Get a single task |
| PUT | `/api/tasks/:id` | Update a task |
| DELETE | `/api/tasks/:id` | Delete a task |
| GET | `/api/tasks/stats` | Get task statistics |

## Search, Filter & Pagination

Examples:

**Search**
```text
GET /api/tasks?search=React
```

**Filter by status**
```text
GET /api/tasks?status=Pending
```

**Filter by priority**
```text
GET /api/tasks?priority=High
```

**Sort tasks**
```text
GET /api/tasks?sort=newest
```

**Pagination**
```text
GET /api/tasks?page=1&limit=5
```

## Task Status
- Pending
- In Progress
- Completed

## Task Priority
- Low
- Medium
- High

## Testing
All REST API endpoints were tested using Postman, including CRUD operations, validation, search, filtering, sorting, pagination, and statistics.

## Author
**Jayashri G.**

GitHub: https://github.com/jayashri20-cell

