# Distributed Job Scheduler

## Source Code Submission
This repository contains the source code for the Distributed Job Scheduler assignment.

A full-stack distributed job scheduling system built with TypeScript.

## Tech Stack

| Layer    | Technology                      |
| -------- | ------------------------------- |
| Backend  | Node.js, Express.js, TypeScript |
| Frontend | React, Vite, TypeScript         |
| Worker   | Node.js, TypeScript             |
| Database | PostgreSQL                      |
| ORM      | Prisma                          |
| Styling  | Tailwind CSS                    |
| Testing  | Jest, Supertest                 |

## Project Structure

```
distributed-job-scheduler/
├── backend/          # Express.js REST API
├── frontend/         # React + Vite SPA
├── worker/           # Background job worker service
├── prisma/           # Database schema and migrations
├── docs/             # Project documentation
└── docker-compose.yml
```

## Prerequisites

- Node.js >= 18
- npm >= 9
- Docker & Docker Compose (for PostgreSQL)

## Getting Started

### 1. Start the Database

```bash
docker-compose up -d
```

### 2. Install Dependencies

```bash
npm run install:all
```

### 3. Set Up Environment Variables

```bash
cp backend/.env.example backend/.env
```

Edit `backend/.env` with your database credentials.

### 4. Run Database Migrations

```bash
npm run prisma:generate
npm run prisma:migrate
```

### 5. Seed the Database (Optional)

```bash
npm run prisma:seed
```

### 6. Start Development Servers

In separate terminals:

```bash
npm run dev:backend    # Starts the API server
npm run dev:frontend   # Starts the React dev server
npm run dev:worker     # Starts the worker process
```

## Available Scripts

| Script             | Description                        |
| ------------------ | ---------------------------------- |
| `install:all`      | Install dependencies for all services |
| `dev:backend`      | Start backend in development mode  |
| `dev:frontend`     | Start frontend in development mode |
| `dev:worker`       | Start worker in development mode   |
| `test`             | Run backend test suite             |
| `prisma:migrate`   | Run Prisma database migrations     |
| `prisma:generate`  | Generate Prisma client             |
| `prisma:seed`      | Seed the database                  |

## Documentation

- [Architecture](./docs/architecture.md)
- [Database Design](./docs/database-design.md)
- [API Documentation](./docs/api-documentation.md)
- [Design Decisions](./docs/design-decisions.md)
- [Testing](./docs/testing.md)

## License

MIT
