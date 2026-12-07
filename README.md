# Extended Task Manager with Categories

Web-based Task Manager application with category management, Supabase database integration, dynamic filtering, and a Task Statistics dashboard.

- **Live Application:** https://vistula-team-project-73399.github.io/vistula-task-manager-extended/
- **Statistics Page:** https://vistula-team-project-73399.github.io/vistula-task-manager-extended/statistics.html
- **Student ID:** `73399`
- **Teammate Student ID:** `73687`

## Database Schema & Relationships
- **`categories`**: `id` (Primary Key), `name` (Text)
- **`tasks`**: `id` (Primary Key), `title` (Text), `description` (Text), `completed` (Boolean), `category_id` (Foreign Key -> `categories.id`, `ON DELETE SET NULL`)
- **Relationship**: One-to-Many (`1:N`) — one category can have multiple tasks via `category_id`.

## Supabase REST API Usage
- `GET /rest/v1/categories?select=*&order=id.asc` — load all categories
- `POST /rest/v1/categories` — create a new category
- `GET /rest/v1/tasks?select=*,categories(name)&order=id.asc` — load tasks with category names
- `POST /rest/v1/tasks` — create a new task
- `PATCH /rest/v1/tasks?id=eq.{id}` — update task details or completion status
- `DELETE /rest/v1/tasks?id=eq.{id}` — delete a task

## Team Collaboration (Pull Requests)
- **PR created in Teammate's Repository (`73687`):** https://github.com/73687/vistula-task-manager-extended/pull/1
- **PR received from Teammate (`73687`):** https://github.com/vistula-team-project-73399/vistula-task-manager-extended/pull/1

## Setup & Deployment
1. Run `database.sql` in Supabase SQL Editor.
2. Add your Supabase URL and API key to `config.json`.
3. Enable GitHub Pages on the `main` branch.
