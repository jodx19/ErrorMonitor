# ErrorMonitor

![.NET 9](https://img.shields.io/badge/.NET-9-512BD4)
![Angular 21](https://img.shields.io/badge/Angular-21-DD0031?logo=angular&logoColor=white)
![Serilog](https://img.shields.io/badge/Serilog-Seq-F7B93E)

A full-stack example of centralized error handling and logging. The ASP.NET Core API catches every unhandled exception in one place, logs it with Serilog to a Seq server together with the user id, and returns a standard `ProblemDetails` response. The Angular client reads that response with an HTTP interceptor and shows a clear message to the user.

## Screenshots

| Dashboard | Seq logs |
|---|---|
| ![Dashboard](docs/dashboard.png) | ![Seq logs](docs/seq-logs.png) |

| Server error message | Connection error |
|---|---|
| ![Error snackbar](docs/error-snackbar.png) | ![Connection error](docs/connection-error.png) |

## How it works

```mermaid
sequenceDiagram
    participant UI as Angular UI
    participant API as ASP.NET Core API
    participant H as GlobalExceptionHandler
    participant S as Serilog
    participant Seq as Seq

    UI->>API: HTTP request (with JWT)
    API->>API: Operation throws (for example NotFoundException)
    API->>H: Exception caught
    H->>S: Log error, user id, trace id
    S->>Seq: Send log event
    H-->>UI: ProblemDetails response (404)
    UI->>UI: Interceptor reads it and shows a message
```

## Features

- **Global exception handling**: `GlobalExceptionHandler` (`IExceptionHandler`) turns exceptions into `ProblemDetails` responses, so controllers need no try/catch blocks
- **Custom exceptions**: `NotFoundException`, `ValidationException`, `UnauthorizedException`, all derived from `AppException`, each mapped to an HTTP status
- **Centralized logging**: Serilog writes to the console, rolling files and Seq
- **User context in logs**: `UserEnricherMiddleware` adds the authenticated user id to each log event
- **JWT authentication**: `POST /api/auth/login` and `GET /api/auth/me`. The login uses a small built-in list of demo users, so it is for demonstration only
- **Test endpoints** under `/api/test` (`ok`, `throw`, `not-found`, `bad-request`, `unauthorized`, `log-levels`) to trigger each kind of error
- **Health check**: `/health` includes a custom check that Seq is reachable
- **Angular client**: standalone components, signals, functional HTTP interceptor, Angular Material, SCSS theme, Vercel config

## Tech stack

| Part | Technology |
|---|---|
| API | ASP.NET Core Web API on .NET 9, Serilog (Console, File, Seq sinks), JWT bearer, health checks |
| Client | Angular 21, Angular Material and CDK, RxJS, SCSS, Vitest |
| Logging server | Seq |
| Container | `ErrorMonitor.API/Dockerfile` |

## Project structure

```text
ErrorMonitor/
├── ErrorMonitor.API/
│   ├── Controllers/    Auth, Test
│   ├── Errors/         GlobalExceptionHandler
│   ├── Exceptions/     AppException and derived types
│   ├── HealthChecks/   SeqHealthCheck
│   └── Middlewares/    UserEnricherMiddleware
├── error-monitor-ui/   Angular client
└── docs/               Screenshots
```

## Getting started

Requirements: .NET 9 SDK, Node.js, and a [Seq](https://datalust.co/seq) server (a local install or a container).

```bash
# API
cd ErrorMonitor.API
dotnet restore
dotnet run        # http://localhost:5151

# Client (second terminal)
cd error-monitor-ui
npm install
npm start         # http://localhost:4200
```

## Configuration

Seq is configured with `SeqSettings:ServerUrl` (default `http://localhost:5341`) and an optional `SeqSettings:ApiKey`. Set the JWT signing settings and the allowed CORS origins in `appsettings.json` or environment variables. Keep real keys out of the repository.

## License

No license file is included in this repository yet.

## Author

Mahmoud El Safi
