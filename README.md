# Electron × ASP.NET Core Todo App

**English** | [日本語](README.ja.md)

A desktop Todo app with an Electron + React + Redux Toolkit (TypeScript) frontend and an ASP.NET Core 8 REST API backed by PostgreSQL.

| | Stack |
|---|---|
| Desktop app (`electron-app/`) | Electron 31 / electron-vite / React 18 / Redux Toolkit / React Router 6 / TypeScript / Bootstrap 5 / Chart.js |
| API (`AspNetCoreApi/`) | ASP.NET Core 8 (Minimal API) / Entity Framework Core / Npgsql / Swagger |
| Database | PostgreSQL |

## Features

- Add, edit and delete tasks with a status (Incomplete / Working / Complete), a category, a detail, a URL and a deadline
- Tasks sorted by deadline, with a category filter
- A pie chart of tasks by status
- Font size setting (saved in `localStorage`)

## API

| Method | Path | Description |
|---|---|---|
| GET | `/tasks` | List tasks |
| GET | `/tasks/{id}` | Get a task |
| POST | `/tasks` | Create a task |
| PUT | `/tasks/{id}` | Update a task |
| DELETE | `/tasks/{id}` | Delete a task |

CORS allows the Electron renderer dev server (`http://localhost:5173`). Swagger UI is available in development.

## Getting started

### API

Create a PostgreSQL database named `vbnetdb` and pass the connection string as an environment variable.
`appsettings.json` has no password; the environment variable overrides it.

```bash
cd AspNetCoreApi
export ConnectionStrings__DefaultConnection="Host=localhost;Database=vbnetdb;Username=postgres;Password=<your password>"
dotnet ef database update   # apply the migrations
dotnet run                  # http://localhost:5266
```

You can also keep it in user secrets: `dotnet user-secrets init` and
`dotnet user-secrets set "ConnectionStrings:DefaultConnection" "<connection string>"`.

### Desktop app

```bash
cd electron-app
npm install
npm run dev
```
