# Server Logging REST API Design

## 1. Requirements
* **Functional**: API must support CRUD operations for server logs and instances.
* **Non-functional**: JWT Authentication, Pagination for all GET methods, and Level 3 Richardson Maturity (HATEOAS).

## 2. Entities
* **Instance**: {id, hostname, ip_address, status}.
* **LogEntry**: {id, timestamp, severity, message, instance_id}.

## 3. Endpoints & Operations
* `GET /api/v1/logs?severity=ERROR&page=1&size=20` - Returns paginated logs.
* `POST /api/v1/logs` - Creates a new log entry (Status 201 Created).
* `GET /api/v1/instances` - Returns cached list of servers.

## 4. Richardson Maturity Model & HATEOAS
Responses include hypermedia links:
`"_links": { "self": "/api/v1/logs/1", "instance": "/api/v1/instances/101" }`.

## 5. Security & Caching
* **Auth**: JWT token required in Authorization header.
* **Caching**: Instance list is cached for 5 minutes; Logs are not cached.
