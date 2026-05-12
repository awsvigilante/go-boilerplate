# Go Boilerplate

A production-ready Go backend service with gRPC support, built with clean architecture and modern best practices. Perfect for building scalable microservices and APIs.

## Features

### Core Framework
- **Echo v4**: High-performance REST API framework
- **gRPC**: Service-to-service communication with Protocol Buffers
- **Clean Architecture**: Organized for testability and maintainability
- **Dependency Injection**: Constructor-based DI throughout

### Database & Persistence
- **PostgreSQL**: Primary database with pgx/v5 driver
- **Migration System**: Tern for schema versioning and management
- **Connection Pooling**: Optimized for production workloads

### Authentication & Security
- **Clerk Integration**: Modern authentication and user management
- **JWT Validation**: Secure token verification
- **Rate Limiting**: 20 requests/second per IP
- **Security Headers**: XSS, CSRF, and clickjacking protection
- **CORS**: Configurable cross-origin resource sharing

### Background Jobs
- **Asynq**: Redis-based distributed task queue
- **Priority Queues**: Critical, default, and low priority jobs
- **Job Scheduling**: Cron-like task scheduling
- **Retry Logic**: Exponential backoff for failed jobs

### Observability
- **New Relic APM**: Application performance monitoring
- **Structured Logging**: JSON logs with Zerolog
- **Distributed Tracing**: Request tracing across services
- **Health Checks**: Readiness and liveness probes
- **Custom Metrics**: Business-specific monitoring

### Email & Communication
- **Resend Integration**: Reliable transactional email delivery
- **HTML Templates**: Pre-built email templates
- **Preview Mode**: Test emails in development

### API Documentation
- **OpenAPI 3.0**: Complete REST API specification
- **Swagger UI**: Interactive API explorer
- **Protocol Buffers**: gRPC service definitions

## Project Structure

```
go-boilerplate/
├── app/                          # Main application
│   ├── cmd/api/                 # Application entry point
│   ├── internal/                # Private application code
│   │   ├── config/              # Configuration management
│   │   ├── database/            # Database setup and migrations
│   │   ├── handler/             # HTTP request handlers
│   │   ├── service/             # Business logic layer
│   │   ├── repository/          # Data access layer
│   │   ├── model/               # Domain models
│   │   ├── middleware/          # HTTP middleware
│   │   ├── lib/                 # Internal shared libraries
│   │   └── validation/          # Request validation
│   ├── pkg/                     # Public/reusable packages
│   ├── static/                  # Static files (OpenAPI spec)
│   ├── templates/               # Email templates
│   ├── go.mod                   # Go module definition
│   ├── go.sum                   # Go module checksums
│   ├── Taskfile.yml             # Task automation
│   └── README.md                # Application documentation
│
├── proto/                       # Protocol Buffer definitions
│   └── api/v1/                 # API version 1
│       ├── service.proto        # gRPC service definitions
│       └── messages.proto       # Message definitions
│
├── .gitignore
├── LICENSE
└── README.md                    # This file
```

## Quick Start

### Prerequisites

- **Go**: 1.24 or higher
- **PostgreSQL**: 16 or higher
- **Redis**: 8 or higher
- **Task**: Optional, for running tasks (install via `go install github.com/go-task/task/v3/cmd/task@latest`)

### Installation

1. Clone the repository:
```bash
git clone https://github.com/sriniously/go-boilerplate.git
cd go-boilerplate
```

2. Navigate to the app directory and install dependencies:
```bash
cd app
go mod download
```

3. Set up environment variables:
```bash
cp .env.sample .env
# Edit .env with your configuration
```

4. Start PostgreSQL and Redis (ensure they're running)

5. Run database migrations:
```bash
task migrations:up
```

6. Start the development server:
```bash
task run
```

The API will be available at `http://localhost:8080`

## Development

### Available Tasks

Run `task help` to see all available commands:

```bash
task help              # Show all available tasks
task run               # Run the application
task test              # Run all tests
task migrations:new    # Create a new database migration
task migrations:up     # Apply pending migrations
task migrations:down   # Rollback last migration
task tidy              # Format code and tidy dependencies
```

### Environment Variables

All configuration uses environment variables prefixed with `BOILERPLATE_`:

```
# Server
BOILERPLATE_PRIMARY.ENV="local|development|production"
BOILERPLATE_SERVER.PORT="8080"
BOILERPLATE_SERVER.CORS_ALLOWED_ORIGINS=""

# Database
BOILERPLATE_DATABASE.HOST="localhost"
BOILERPLATE_DATABASE.PORT="5432"
BOILERPLATE_DATABASE.USER="postgres"
BOILERPLATE_DATABASE.PASSWORD=""
BOILERPLATE_DATABASE.NAME="boilerplate"

# Authentication
BOILERPLATE_AUTH.SECRET_KEY="your-secret-key"

# Email
BOILERPLATE_INTEGRATION.RESEND_API_KEY="your-resend-key"

# Redis
BOILERPLATE_REDIS.ADDRESS="redis://localhost:6379"

# Observability
BOILERPLATE_OBSERVABILITY.SERVICE_NAME="boilerplate"
BOILERPLATE_OBSERVABILITY.NEW_RELIC.LICENSE_KEY="your-key"
```

See `app/.env.sample` for the complete list.

### Project Organization

#### `cmd/api/`
Entry point for the application. Contains `main.go` which initializes all services and starts the server.

#### `internal/`
Private application code not meant to be imported by external packages:
- **handler/**: HTTP request handlers for REST endpoints
- **service/**: Business logic and use case implementations
- **repository/**: Data access layer for database operations
- **model/**: Domain models and entities
- **middleware/**: HTTP middleware (auth, logging, rate limiting, etc.)
- **config/**: Configuration loading and management
- **database/**: Database setup and migrations
- **lib/**: Internal utility libraries (email, jobs, etc.)

#### `pkg/`
Public packages that can be imported by other projects. Use this for reusable code that other services might depend on.

#### `proto/`
Protocol Buffer definitions for gRPC services:
- `api/v1/`: Current API version
- `service.proto`: gRPC service definitions
- `messages.proto`: Message type definitions

### Testing

Run all tests:
```bash
go test ./...
```

Run tests with coverage:
```bash
go test -cover ./...
```

Run integration tests (requires containers):
```bash
go test -tags=integration ./...
```

### Code Quality

Format and tidy your code:
```bash
task tidy
```

This will:
- Format all Go files
- Tidy module dependencies
- Verify dependencies

## Architecture

This project follows **clean architecture** principles:

```
HTTP Request
     ↓
  Handler    ← Parses request, calls service
     ↓
  Service    ← Implements business logic
     ↓
Repository   ← Accesses data layer
     ↓
  Database   ← Persists data
```

### Key Principles

1. **Dependency Inversion**: High-level modules don't depend on low-level details
2. **Single Responsibility**: Each layer has a single, well-defined purpose
3. **Testability**: Dependencies are injected, making code easy to test
4. **Maintainability**: Clear separation of concerns makes the codebase easy to navigate

## gRPC & Service Communication

For inter-service communication:

1. Define your proto files in `proto/api/v1/`
2. Compile to Go code using `protoc`
3. Implement gRPC servers in `internal/lib/` or `pkg/`
4. Call external services from handlers/services

Proto files support multiple versions (v1, v2, etc.) for backwards compatibility.

## Production Checklist

- [ ] Use production environment variables
- [ ] Enable HTTPS/TLS
- [ ] Configure production database with backups
- [ ] Set up monitoring and alerts
- [ ] Configure log aggregation
- [ ] Enable rate limiting appropriately
- [ ] Implement proper error handling
- [ ] Set up CI/CD pipeline
- [ ] Enable graceful shutdown
- [ ] Configure auto-scaling

## Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/amazing-feature`
3. Make your changes
4. Run tests and linters: `task tidy && go test ./...`
5. Commit your changes: `git commit -m 'Add amazing feature'`
6. Push to the branch: `git push origin feature/amazing-feature`
7. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Support

For questions, issues, or suggestions:
- Open an issue on GitHub
- Check existing documentation in `app/README.md`
- Review the architecture and code structure

---

Built with ❤️ using Go, Echo, and gRPC.
