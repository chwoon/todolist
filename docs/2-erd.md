# TodoList ERD

This ERD is based on [docs/1-prd.md](./1-prd.md) and the required stack:
React + Vite + TypeScript frontend, Node.js + Express + JavaScript + `pg` backend, Supabase PostgreSQL only, backend JWT auth, and no Supabase Auth.

The schema is intentionally minimal. Todo signup/login/list/add/complete/delete needs only two tables:
`users` for local credentials, and `todos` for user-owned todo records.

## 1. Mermaid ERD

```mermaid
erDiagram
    USERS ||--o{ TODOS : owns

    USERS {
        uuid id PK
        varchar email UK
        text password_hash
        timestamptz created_at
    }

    TODOS {
        uuid id PK
        uuid user_id FK
        varchar title
        boolean is_completed
        timestamptz completed_at
        timestamptz created_at
    }
```

## 2. Table Roles

- `users`: Stores local account credentials for signup/login and is the identity anchor for JWT-authenticated requests.
- `todos`: Stores each todo item owned by exactly one user.

## 3. Column Details

### 3.1 `users`

| Column | Type | Constraints | Purpose |
| --- | --- | --- | --- |
| `id` | `uuid` | `PRIMARY KEY`, `DEFAULT gen_random_uuid()` | Stable internal user identifier used by JWT payloads and todo ownership. |
| `email` | `varchar(255)` | `NOT NULL`, `UNIQUE` | Login identifier. Uniqueness prevents duplicate accounts. |
| `password_hash` | `text` | `NOT NULL` | Hashed password stored by the backend. The plain password is never persisted. |
| `created_at` | `timestamptz` | `NOT NULL`, `DEFAULT now()` | Records when the account was created. |

### 3.2 `todos`

| Column | Type | Constraints | Purpose |
| --- | --- | --- | --- |
| `id` | `uuid` | `PRIMARY KEY`, `DEFAULT gen_random_uuid()` | Stable identifier for each todo. |
| `user_id` | `uuid` | `NOT NULL`, `FOREIGN KEY -> users.id`, `ON DELETE CASCADE` | Links each todo to its owner and supports per-user list filtering. |
| `title` | `varchar(255)` | `NOT NULL`, `CHECK (char_length(trim(title)) > 0)` | Todo text shown in the list UI. |
| `is_completed` | `boolean` | `NOT NULL`, `DEFAULT false` | Current completion state used by the complete/uncomplete flow and list rendering. |
| `completed_at` | `timestamptz` | `NULLABLE`, `CHECK ((is_completed = false AND completed_at IS NULL) OR (is_completed = true AND completed_at IS NOT NULL))` | Stores when a todo was completed so the app can distinguish fresh vs completed items. |
| `created_at` | `timestamptz` | `NOT NULL`, `DEFAULT now()` | Sorts newly created todos and supports auditability. |

## 4. Relationship Explanations

### 4.1 `users` 1 : N `todos`

- One user can own many todos, which matches the product requirement that each user manages a private list.
- `todos.user_id` is required so the backend can fetch only the authenticated user's records.
- `ON DELETE CASCADE` is needed so deleting a user account removes all dependent todos and keeps the database consistent.
- This relationship is also the enforcement point for authorization: the backend can verify ownership by comparing the JWT user id with `todos.user_id`.

### 4.2 Why no separate auth/session tables

- JWT auth is handled by the backend and is stateless, so the database does not need session storage for login.
- Refresh tokens are not required by the PRD, so adding token tables would increase complexity without supporting a listed feature.
- Supabase Auth is explicitly out of scope, so local `users` rows are the source of truth for authentication.

## 5. Why This Is Minimal and Practical

- Only two tables are needed to support signup, login, add, complete, delete, and list todos.
- `users` stores just enough information for local auth: a unique email, a password hash, and timestamps.
- `todos` stores just enough information for list and completion behavior without introducing extra workflow tables.
- The `completed_at` column is justified because the PRD asks for completed vs incomplete state visibility, and it preserves when completion happened.
- The schema avoids soft delete, roles, sharing, and audit-history tables because none of those features are in scope.

## 6. Implementation Notes

- Enable `pgcrypto` in Supabase PostgreSQL so `gen_random_uuid()` works.
- Create an index on `todos(user_id, created_at DESC)` or at least on `todos(user_id)` to make per-user list queries fast.
- Keep password hashing in the backend using a one-way hash such as bcrypt or argon2; the database should never store plain passwords.
- Enforce ownership checks in the API before updating, completing, or deleting a todo.
- If the app later adds edit/history/share features, the schema can grow from this base without restructuring the core auth and todo model.
