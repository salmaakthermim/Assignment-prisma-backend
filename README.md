# prisma-express-blog (backend)

> A small Express + Prisma backend for a blog + Projects + admin authentication

### Backend Live URL

[https://b5a7-prisma-backend.onrender.com/](https://b5a7-prisma-backend.onrender.com/)

### Admin Credential

    Email: towhidkarim123@gmail.com
    Password: 123456

## Tech stack

- Node.js + TypeScript
- Express
- Prisma (PostgreSQL)
- bcryptjs (password hashing)
- tsx (dev runner)

## Quick start

1. Install dependencies (using pnpm):

   `pnpm install`

2. Create a `.env` file in the project root with the values described in the Environment section below.

3. Generate Prisma client (if changing schema):

   `pnpm prisma generate`

4. Run the dev server:

   `pnpm dev`

The server will run on the port defined by `PORT` env var (defaults to 4000). The API base path is `/api`.

## Environment variables

- `DATABASE_URL` - A PostgreSQL connection string used by Prisma.
- `PORT` - (optional) Port for the Express server. Defaults to `4000`.
- `ADMIN_EMAIL` - Email to seed an admin user via the `/api/user/admin-seed` endpoint.
- `ADMIN_PASSWORD` - Password to seed the admin user.

Example `.env`:

```
DATABASE_URL="postgresql://user:pass@localhost:5432/dbname?schema=public"
PORT=4000
ADMIN_EMAIL='admin@example.com'
ADMIN_PASSWORD='changeme'
```

## Prisma schema

The Prisma schema (in `prisma/schema.prisma`) contains three models:

- User - id, userName, email, password
- Posts - id, title, description, thumbnailUrl, content, createdAt, updatedAt
- Projects - id, name, thumbnailUrl, projectUrl, liveUrl, description, features (string[])

Run migrations and generate the client using Prisma commands. Example:

`pnpm prisma migrate dev --name init`

`pnpm prisma generate` or alternatively

`pnpm prisma db push`

## API Reference

Base URL: http://localhost:4000/api

All responses follow a consistent JSON shape:

```ts
{
"message": string,
"statusCode": number,
"data": any
}
```

Endpoints:

- Posts

  - `POST /api/posts/create`

    - Body: { title: string, description?: string, thumbnailUrl?: string, content: string }
    - Response: created post object

  - `GET /api/posts/get/:id`

    - Response: single post object (or null if not found)

  - `GET /api/posts/get-all`

    - Response: array of posts ordered by createdAt desc

  - `PATCH /api/posts/update/:id`

    - Body:

    ```
     { title?: string, description?: string, thumbnailUrl?: string, content?: string }
    ```

    - Response: updated post object

  - `DELETE /api/posts/delete/:id`
    - Response: deleted post object

- Projects

  - `POST /api/projects/create`

    - Body:

    ```
    { name: string, description: string, thumbnailUrl?: string, features: string[], liveUrl: string, projectUrl: string }
    ```

    - Response: created project object

  - `GET /api/projects/get/:id`

    - Response: single project object (or null if not found)

  - `GET /api/projects/get-all`

    - Response: array of projects ordered by id desc

  - `PATCH /api/projects/update/:id`

    - Body:

    ```
     { name?: string, description?: string, thumbnailUrl?: string, features?: string[], liveUrl?: string, projectUrl?: string }
    ```

    - Response: updated project object

  - `DELETE /api/projects/delete/:id`
    - Response: deleted project object

- User / Admin

  - `POST /api/user/admin-seed`

    - Seeds or updates an admin user using `ADMIN_EMAIL` and `ADMIN_PASSWORD` from environment variables. No body required.
    - Response: success message

  - `POST /api/user/admin-sign-in`

    - Body:

    ```
     { email: string, password: string }
    ```

    - Response: On success returns the user object (includes hashed password currently).

  - `GET /api/user/get-dashboard-data`
    - Response: { postData: Post[], projectData: Project[] }
    - Note: postData omits content and updatedAt in the dashboard query.

## Notes & Caveats

- The admin sign-in endpoint validates credentials and returns the user record. Suitable for using JWT based authentication on the frontend

- Validation: Basic required-field checks exist, but payload validation is minimal.

- Error handling: The app uses a global error handler and a consistent `sendResponse` wrapper. Unexpected errors return 500 with a generic message.

## Project structure (key files)

- `src/server.ts` - starts the Express server
- `src/app.ts` - Express app, middleware and router registration
- `src/router.ts` - mounts `posts`, `projects`, and `user` routers at `/api`
- `src/modules/*` - route and controller implementations
- `prisma/schema.prisma` - Prisma schema
- `generated/prisma` - generated Prisma client (already included)

## Scripts

- pnpm dev - run the app in watch/dev mode (uses `tsx`)
- pnpm start - run the app once

---
