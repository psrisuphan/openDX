# openDX

*open Daily eXpenses*

openDX is an open-source web application for recording and tracking personal daily expenses. It is designed mobile-first and can be used from any device through a web browser or installed as a Progressive Web App.

A second edition built with Laravel Rust is in [psrisuphan/openDX-laravel-rust](https://github.com/psrisuphan/openDX-laravel-rust). Both editions share one database, so a user can sign in to either app with the same account and see the same data.

> **Status:** In development (Phase 1). Features listed below describe the planned scope and are not yet complete.

## Features

- Record, edit, delete and restore expenses, with a 7-day trash
- Categories, tags, payment methods and receipt photos
- Pending expenses and recurring expenses (for example, monthly subscriptions)
- Daily, weekly, monthly and custom-range summaries with a category breakdown
- Multi-user accounts, each user sees only their own data
- Thai and English user interface

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | Angular 22 |
| Backend | ASP.NET Core Web API (.NET 10) |
| Database | PostgreSQL, shared with the Laravel Rust edition |
| File storage | S3-compatible Blob Storage (receipt photos), shared with the Laravel Rust edition |

## Repository structure

```
openDX/
├── client/   Angular frontend
├── server/   ASP.NET Core Web API (OpenDX.slnx)
└── docs/     Requirements and design documents
```

## Documentation

| Document | Description |
|---|---|
| [Software Requirements Specification v1.1](docs/openDX_SRS_v1.1.pdf) | Scope, functional and non-functional requirements (in Thai) |
| [Architecture](docs/designs/architecture.md) | System structure, layers and conventions |
| [Data model](docs/designs/data-model.md) | Database schema, constraints and indexes |
| [Design notes](docs/designs/design-notes.md) | Design and implementation decisions |
| [Shared database](docs/designs/shared-database.md) | Rules both editions follow when sharing the database |

## Getting started

### Prerequisites

- [.NET 10 SDK](https://dotnet.microsoft.com/download)
- [Node.js](https://nodejs.org/) (current LTS) and npm
- [Docker](https://www.docker.com/) with Docker Compose

### 1. Start the database

From the repository root, create a `.env` file from the example and set a username and password for the local PostgreSQL database:

```bash
cp .env.example .env
```

Then start PostgreSQL:

```bash
docker compose up -d
```

The database listens on `127.0.0.1:5432` and its data is kept in a Docker volume. To remove the database and all of its data, run `docker compose down -v`.

> The `POSTGRES_*` values are applied only when the volume is first created. If you change them later, run `docker compose down -v` and start the database again.

### 2. Configure the API

The API reads its connection string from [user secrets](https://learn.microsoft.com/aspnet/core/security/app-secrets) during development. Use the same values as in your `.env` file:

```bash
cd server/OpenDX.Api
dotnet user-secrets set "ConnectionStrings:Default" "Host=localhost;Port=5432;Database=<POSTGRES_DB>;Username=<POSTGRES_USER>;Password=<POSTGRES_PASSWORD>"
```

In other environments, set the environment variable `ConnectionStrings__Default` instead.

### 3. Run the API

From `server/OpenDX.Api`:

```bash
dotnet run --launch-profile http
```

The API runs at `http://localhost:5139`.

### 4. Run the client

In a second terminal, from the repository root:

```bash
cd client
npm install
npm start
```

Open `http://localhost:4200`. During development, requests to `/api` are forwarded to the API by the Angular dev server (see `client/proxy.conf.json`).

## License

This project is licensed under the [MIT License](LICENSE).
