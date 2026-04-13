# Expenses Tracker API

Go backend using the Echo framework for the expenses tracking application.

## Getting Started

```bash
go mod init github.com/KKogaa/expenses-tracker-api
go run main.go
```

## Structure

- `/cmd` - Application entrypoints
- `/internal/handlers` - HTTP handlers
- `/internal/models` - Data models
- `/internal/repository` - Database access layer
- `/internal/services` - Business logic
- `/internal/middleware` - Echo middleware
- `/pkg/config` - Configuration

## API

Runs on `:8080` by default.
