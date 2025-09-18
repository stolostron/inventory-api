# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is the Kessel Asset Inventory API, a Go-based microservice that implements a common inventory system with eventing capabilities. The project uses the Kratos framework and follows a clean architecture pattern with clear separation between API, business logic, and data layers.

## Common Commands

### Setup and Build
- `make init` - Install required development tools (protoc plugins, kratos, wire, etc.)
- `make build` - Build the binary to `./bin/inventory-api`
- `make generate` - Run code generation (wire, protobuf, etc.)
- `make all` - Generate API protos, run code generation

### API Development
- `make api` - Generate API protos with buf (includes breaking change detection against buf.build registry)
- `make api_breaking` - Generate API protos allowing breaking changes
- Protobuf files are in `api/` directory using buf for generation

### Testing and Quality
- `make test` - Run unit tests (excludes slow e2e tests by default)
- `make lint` - Run golangci-lint in Docker container
- `make pr-check` - Full CI pipeline: generate, test, lint, build

### Running Locally
- `make migrate` - Run database migrations
- `make run` - Run API server locally with `.inventory-api.yaml` config
- `make inventory-up` - Start full stack with docker-compose (inventory-api, relations-api, spicedb, postgres)
- `make inventory-down` - Stop docker-compose stack

### Authentication Variants
- `make inventory-up-sso` - Start with Keycloak SSO integration
- `make inventory-up-kafka` - Start with Kafka integration
- `make get-token` - Generate SSO token for testing

## Architecture

### Code Organization
The project follows Clean Architecture principles:

**Command Layer** (`cmd/`)
- Entry point with Cobra CLI commands
- `serve` - Main API server command
- `migrate` - Database migration command
- Configuration loading via Viper with YAML configs

**API Layer** (`api/`)
- Protocol Buffers definitions for gRPC and HTTP APIs
- Uses buf for code generation and schema management
- Generates both gRPC services and OpenAPI specs

**Service Layer** (`internal/server/`)
- HTTP and gRPC server implementations
- Middleware for authentication, authorization, tracing
- Request/response transformation between API and business models

**Business Logic** (`internal/biz/`)
- Domain models and use cases
- Resource types: hosts, k8s-clusters, k8s-policies, notifications-integrations
- Relationship management between resources
- Pass-through calls to data layer with business validation

**Data Layer** (`internal/storage/`)
- GORM-based data access with PostgreSQL and SQLite support
- Database schema and migrations
- Repository pattern implementation

**Cross-cutting Concerns**
- `internal/authn/` - Authentication (guest, PSK, OIDC)
- `internal/authz/` - Authorization (allow-all, Kessel relations API integration)
- `internal/eventing/` - Event publishing (stdout, Kafka)
- `internal/middleware/` - HTTP/gRPC middleware

### Key Components

**Resource Types**: RHEL hosts, Kubernetes clusters, Kubernetes policies, notification integrations
**Relationships**: Defines how resources relate to each other (e.g., k8s-policy propagated to k8s-cluster)
**Eventing**: CloudEvents-based event publishing for resource changes
**Multi-tenancy**: Built-in support via reporter_id and workspace isolation

## Configuration

Primary config file: `.inventory-api.yaml` (for local development)
- Server settings (HTTP/gRPC ports)
- Database configuration (PostgreSQL/SQLite)
- Authentication/authorization settings
- Event publishing configuration

Environment-based configs:
- `inventory-api-compose.yaml` - Docker compose setup
- `sso-inventory-api.yaml` - SSO integration
- `kafka-inventory-api.yaml` - Kafka integration

## Development Workflow

1. **API Changes**: Modify protobuf files in `api/`, run `make api`
2. **Business Logic**: Update models/use cases in `internal/biz/`
3. **Data Layer**: Modify storage layer and run `make migrate`
4. **Testing**: Run `make pr-check` before submitting PRs

## Testing

- Unit tests exclude slow e2e tests by default
- E2e tests available but disabled in default test run for performance
- Tests can be run against both SQLite (local) and PostgreSQL (docker-compose)
- Integration testing via docker-compose with full stack

## Container and Deployment

- Uses multi-stage Dockerfile for building
- Supports both Docker and Podman
- Clowder integration for OpenShift deployment
- Default container registry: `quay.io/cloudservices/kessel-inventory`