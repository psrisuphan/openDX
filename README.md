# openDX

*open Daily eXpenses*

openDX is an open-source web application for recording and tracking personal daily expenses. It is designed mobile-first and can be used from any device through a web browser or installed as a Progressive Web App.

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
| Database | PostgreSQL |
| File storage | Blob Storage (receipt photos) |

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
| [Software Requirements Specification v1.0](docs/openDX_SRS_v1.0.pdf) | Scope, functional and non-functional requirements (in Thai) |
| [Architecture](docs/designs/architecture.md) | System structure, layers and conventions |
| [Data model](docs/designs/data-model.md) | Database schema, constraints and indexes |
| [Design notes](docs/designs/design-notes.md) | Design and implementation decisions |

## Getting started

Setup instructions will be added once the local development environment is available.

## License

This project is licensed under the [MIT License](LICENSE).
