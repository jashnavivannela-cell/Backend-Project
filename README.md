# Week 3 — Task Management REST API

A backend project built with **Node.js, Express, MongoDB, Mongoose, JWT, and Jest**. It provides user registration/login and authenticated CRUD operations for personal tasks.

## Features

- RESTful endpoints for health checks, authentication, and task CRUD.
- JWT bearer-token authentication.
- Password hashing with bcrypt.
- Per-user data isolation: users can only read/update/delete their own tasks.
- Request validation, consistent JSON errors, and not-found handling.
- Helmet security headers, configurable CORS, JSON request-size limit, and rate limiting.
- Pagination and filtering by task status.
- Automated API tests with Jest, Supertest, and an in-memory MongoDB test database.

## Requirements

- Node.js 20 or newer
- npm
- MongoDB locally, or a MongoDB Atlas connection string

## Setup

1. Extract the ZIP and open a terminal in this folder.
2. Install dependencies:

   ```bash
   npm install
   ```

3. Create your environment file:

   **Windows PowerShell**
   ```powershell
   Copy-Item .env.example .env
   ```

   **macOS/Linux**
   ```bash
   cp .env.example .env
   ```

4. Edit `.env`. Set `MONGODB_URI` to your MongoDB connection string and replace `JWT_SECRET` with a long random secret (at least 32 characters). Do not commit `.env`.
5. Ensure MongoDB is running if you use a local URI.
6. Start the server:

   ```bash
   npm run dev
   ```

   The API listens at `http://localhost:5000` by default.

## Quick check

```bash
curl http://localhost:5000/api/health
```

Expected response:

```json
{
  "success": true,
  "data": {
    "status": "ok",
    "service": "task-management-api"
  }
}
```

## Run tests

```bash
npm test
```

Tests use `mongodb-memory-server`, which downloads a compatible MongoDB binary on first run if it is not already cached. An internet connection may be required on that first run. Tests do not use your development database.

For coverage:

```bash
npm run test:coverage
```

## Typical workflow

1. `POST /api/auth/register` with name, email, and password.
2. Copy the returned token.
3. Send `Authorization: Bearer YOUR_TOKEN` with `/api/tasks` requests.
4. Create, list, update, or delete tasks.

See [API_DOCUMENTATION.md](./API_DOCUMENTATION.md) for complete endpoint details, request/response examples, status codes, and validation rules.

## Project structure

```text
week3-backend-api/
├── src/
│   ├── config/db.js
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── app.js
│   └── server.js
├── tests/api.test.js
├── .env.example
├── .gitignore
├── API_DOCUMENTATION.md
├── package.json
└── README.md
```

## Security notes

- Passwords are stored as bcrypt hashes, never returned by the API.
- Configure a strong, private `JWT_SECRET` and keep `.env` out of version control.
- Set `CORS_ORIGIN` to the frontend origin(s) before deployment.
- Use HTTPS and a managed secrets store in production.
- Rate limiting is enabled; tune it for your deployment and traffic.
- Add monitoring, backups, and a production deployment checklist before exposing this API publicly.

## Git-ready setup

```bash
git init
git add .
git commit -m "Build task management REST API"
```

This folder intentionally excludes `.env`, `node_modules`, and generated coverage output.
