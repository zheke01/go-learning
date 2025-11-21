# Go Learning Resources

This is my public repository to store links, resources, and information about Golang and what one would need to build production-ready, clean Go applications.

## Table of Contents

- [Getting Started](#getting-started)
- [Language Fundamentals](#language-fundamentals)
- [Advanced Topics](#advanced-topics)
- [Production-Ready Practices](#production-ready-practices)
- [Clean Code & Best Practices](#clean-code--best-practices)
- [Essential Libraries & Tools](#essential-libraries--tools)
- [Testing](#testing)
- [Performance & Optimization](#performance--optimization)
- [Concurrency](#concurrency)
- [Web Development](#web-development)
- [Database & Storage](#database--storage)
- [DevOps & Deployment](#devops--deployment)
- [Learning Resources](#learning-resources)

## Getting Started

### Official Documentation
- [Official Go Website](https://go.dev/)
- [Go Documentation](https://go.dev/doc/)
- [A Tour of Go](https://go.dev/tour/) - Interactive introduction to Go
- [Go by Example](https://gobyexample.com/) - Hands-on introduction using annotated example programs
- [Effective Go](https://go.dev/doc/effective_go) - Tips for writing clear, idiomatic Go code

### Installation & Setup
- [Download Go](https://go.dev/dl/)
- [Getting Started Tutorial](https://go.dev/doc/tutorial/getting-started)
- [How to Write Go Code](https://go.dev/doc/code)

## Language Fundamentals

### Core Concepts
- **Variables & Types**: Basic types, type inference, constants
- **Control Structures**: if, for, switch, defer
- **Functions**: Multiple return values, named returns, variadic functions
- **Data Structures**: Arrays, slices, maps, structs
- **Pointers**: Understanding pointer basics and usage
- **Methods & Interfaces**: Defining methods, interface implementation
- **Error Handling**: Error type, custom errors, error wrapping

### Key Resources
- [Go Spec](https://go.dev/ref/spec) - Language specification
- [Go Standard Library](https://pkg.go.dev/std) - Standard library documentation
- [Go FAQ](https://go.dev/doc/faq) - Frequently asked questions

## Advanced Topics

### Generics
- [Go Generics Tutorial](https://go.dev/doc/tutorial/generics)
- [Type Parameters Proposal](https://go.googlesource.com/proposal/+/refs/heads/master/design/43651-type-parameters.md)

### Reflection
- [The Laws of Reflection](https://go.dev/blog/laws-of-reflection)
- [reflect package](https://pkg.go.dev/reflect)

### Context
- [Go Concurrency Patterns: Context](https://go.dev/blog/context)
- [context package](https://pkg.go.dev/context)

### Modules & Dependencies
- [Go Modules](https://go.dev/blog/using-go-modules)
- [Module Mirror & Checksum Database](https://go.dev/blog/module-mirror-launch)

## Production-Ready Practices

### Project Structure
- [Standard Go Project Layout](https://github.com/golang-standards/project-layout)
- Directory structure best practices
- Organizing packages effectively

### Configuration Management
- Environment variables
- Configuration files (YAML, JSON, TOML)
- [Viper](https://github.com/spf13/viper) - Configuration solution
- [envconfig](https://github.com/kelseyhightower/envconfig) - Environment variable configuration

### Logging
- [logrus](https://github.com/sirupsen/logrus) - Structured logger
- [zap](https://github.com/uber-go/zap) - Fast, structured, leveled logging
- [zerolog](https://github.com/rs/zerolog) - Zero allocation JSON logger
- Structured logging best practices

### Error Handling & Recovery
- Error wrapping with `fmt.Errorf` and `%w` (Go 1.13+)
- [errors package](https://pkg.go.dev/errors) - Standard library error handling
- Panic recovery in production
- Custom error types

### Monitoring & Observability
- [Prometheus](https://prometheus.io/) - Metrics and monitoring
- [OpenTelemetry](https://opentelemetry.io/) - Observability framework
- Distributed tracing
- Health checks and readiness probes

## Clean Code & Best Practices

### Code Style & Formatting
- [gofmt](https://pkg.go.dev/cmd/gofmt) - Standard code formatter
- [goimports](https://pkg.go.dev/golang.org/x/tools/cmd/goimports) - Updates import lines
- [golangci-lint](https://golangci-lint.run/) - Fast linters runner

### Code Quality
- [Go Code Review Comments](https://github.com/golang/go/wiki/CodeReviewComments)
- [Uber Go Style Guide](https://github.com/uber-go/guide/blob/master/style.md)
- [Effective Go](https://go.dev/doc/effective_go)
- [Go Proverbs](https://go-proverbs.github.io/)

### Design Patterns
- [Go Patterns](https://github.com/tmrts/go-patterns) - Curated list of Go design patterns
- SOLID principles in Go
- Dependency injection
- Factory, Builder, Singleton patterns

### Code Organization
- Package naming conventions
- Interface design
- Avoiding circular dependencies
- Separation of concerns

## Essential Libraries & Tools

### Web Frameworks
- [Gin](https://github.com/gin-gonic/gin) - HTTP web framework
- [Echo](https://github.com/labstack/echo) - High performance web framework
- [Fiber](https://github.com/gofiber/fiber) - Express-inspired web framework
- [Chi](https://github.com/go-chi/chi) - Lightweight router

### CLI Tools
- [Cobra](https://github.com/spf13/cobra) - CLI library
- [urfave/cli](https://github.com/urfave/cli) - Simple CLI framework

### Validation
- [validator](https://github.com/go-playground/validator) - Struct and field validation
- [ozzo-validation](https://github.com/go-ozzo/ozzo-validation) - Idiomatic validation

### Serialization
- [encoding/json](https://pkg.go.dev/encoding/json) - Standard JSON
- [protobuf](https://google.golang.org/protobuf) - Protocol Buffers
- [msgpack](https://github.com/vmihailenco/msgpack) - MessagePack

### HTTP Clients
- [net/http](https://pkg.go.dev/net/http) - Standard HTTP client
- [resty](https://github.com/go-resty/resty) - Simple HTTP and REST client
- [req](https://github.com/imroc/req) - Simple HTTP client

## Testing

### Testing Fundamentals
- [testing package](https://pkg.go.dev/testing) - Standard testing
- Table-driven tests
- Test coverage with `go test -cover`
- Benchmarking with `go test -bench`

### Testing Libraries
- [testify](https://github.com/stretchr/testify) - Testing toolkit
- [gomock](https://go.uber.org/mock) - Mocking framework
- [ginkgo](https://github.com/onsi/ginkgo) - BDD testing framework
- [httptest](https://pkg.go.dev/net/http/httptest) - HTTP testing utilities

### Integration Testing
- [dockertest](https://github.com/ory/dockertest) - Testing with Docker containers
- [testcontainers-go](https://github.com/testcontainers/testcontainers-go) - Docker container testing

## Performance & Optimization

### Profiling
- [pprof](https://pkg.go.dev/net/http/pprof) - Runtime profiling
- CPU profiling
- Memory profiling
- Goroutine profiling

### Benchmarking
- Writing benchmarks
- [benchstat](https://pkg.go.dev/golang.org/x/perf/cmd/benchstat) - Statistical analysis
- Avoiding common pitfalls

### Optimization Techniques
- Reducing allocations
- String building with `strings.Builder`
- Sync.Pool for object reuse
- Compiler optimizations

## Concurrency

### Goroutines & Channels
- [Go Concurrency Patterns](https://go.dev/blog/pipelines)
- Channel patterns
- Select statement
- Worker pools

### Synchronization
- [sync package](https://pkg.go.dev/sync) - Synchronization primitives
- Mutex, RWMutex
- WaitGroup
- Once, Cond

### Advanced Patterns
- [Concurrency is not parallelism](https://go.dev/blog/waza-talk)
- [Share Memory By Communicating](https://go.dev/blog/codelab-share)
- Rate limiting
- Circuit breakers

## Web Development

### RESTful APIs
- REST API design principles
- JSON handling
- Middleware patterns
- Request validation

### GraphQL
- [gqlgen](https://github.com/99designs/gqlgen) - GraphQL server
- [graphql-go](https://github.com/graphql-go/graphql) - GraphQL implementation

### WebSockets
- [gorilla/websocket](https://github.com/gorilla/websocket) - WebSocket library
- Real-time communication patterns

### Authentication & Authorization
- JWT with [golang-jwt](https://github.com/golang-jwt/jwt)
- OAuth2 with [oauth2](https://pkg.go.dev/golang.org/x/oauth2)
- Session management
- RBAC implementation

## Database & Storage

### SQL Databases
- [database/sql](https://pkg.go.dev/database/sql) - Standard database interface
- [sqlx](https://github.com/jmoiron/sqlx) - Extensions to database/sql
- [GORM](https://gorm.io/) - ORM library
- [pgx](https://github.com/jackc/pgx) - PostgreSQL driver

### NoSQL Databases
- [mongo-driver](https://github.com/mongodb/mongo-go-driver) - MongoDB driver
- [redis](https://github.com/redis/go-redis) - Redis client
- [elastic](https://github.com/elastic/go-elasticsearch) - Elasticsearch client

### Migrations
- [golang-migrate](https://github.com/golang-migrate/migrate) - Database migrations
- [goose](https://github.com/pressly/goose) - Database migration tool

### Caching
- In-memory caching strategies
- [bigcache](https://github.com/allegro/bigcache) - Fast, concurrent cache
- [ristretto](https://github.com/dgraph-io/ristretto) - High performance cache

## DevOps & Deployment

### Containerization
- [Docker](https://www.docker.com/) - Containerization platform
- Multi-stage Docker builds
- Dockerfile best practices
- Docker Compose for local development

### Kubernetes
- Deploying Go apps to Kubernetes
- Health checks and probes
- ConfigMaps and Secrets
- [client-go](https://github.com/kubernetes/client-go) - Kubernetes client

### CI/CD
- GitHub Actions for Go
- GitLab CI for Go
- Testing in CI/CD pipelines
- Automated deployments

### Build & Release
- Cross-compilation
- Version management
- [GoReleaser](https://goreleaser.com/) - Release automation
- Binary size optimization

## Learning Resources

### Books
- "The Go Programming Language" by Alan Donovan & Brian Kernighan
- "Concurrency in Go" by Katherine Cox-Buday
- "Learning Go" by Jon Bodner
- "Go in Action" by William Kennedy
- "Ultimate Go Notebook" by William Kennedy

### Online Courses
- [Exercism Go Track](https://exercism.org/tracks/go) - Free coding exercises
- [Go Training](https://github.com/ardanlabs/gotraining) - Ardan Labs training
- [Learn Go with Tests](https://quii.gitbook.io/learn-go-with-tests/) - TDD approach

### Communities
- [Go Forum](https://forum.golangbridge.org/)
- [Gophers Slack](https://gophers.slack.com/)
- [r/golang](https://www.reddit.com/r/golang/) - Reddit community
- [Go Time Podcast](https://changelog.com/gotime)

### Blogs & Articles
- [The Go Blog](https://go.dev/blog/)
- [Dave Cheney's Blog](https://dave.cheney.net/)
- [Ardan Labs Blog](https://www.ardanlabs.com/blog/)
- [GolangBot](https://golangbot.com/)

### Newsletters
- [Golang Weekly](https://golangweekly.com/)
- [Go Developer Network](https://www.go-lang.dev/)

### YouTube Channels
- [Ardan Labs](https://www.youtube.com/@ardanlabs) - Training and education
- [GopherCon](https://www.youtube.com/@GopherAcademy) - Conference talks
- [JustForFunc](https://www.youtube.com/@justforfunc) - Archive of Go programming content (inactive since 2019)

---

## Contributing

Feel free to submit pull requests to add more resources, fix broken links, or improve the organization of this repository.

## License

This repository is provided as-is for educational purposes.
