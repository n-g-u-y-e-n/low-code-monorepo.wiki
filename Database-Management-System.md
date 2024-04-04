# Architecture

## Tech-stack
- [PostgREST](https://postgrest.org/en/v12/)
- [Docker Engine API Client](https://pkg.go.dev/github.com/docker/docker/client#section-readme)
- [Postgres 16](https://hub.docker.com/_/postgres)
- [postgres-meta](https://github.com/supabase/postgres-meta)

## Implementation Approach
- The current implementation will only focus on getting the service to work in a single host machine with Docker Engine.

```mermaid
graph LR
  subgraph "API Gateway"
    U[User] -- Incoming Requests --> S[Server]
  end
  subgraph "Internal Components"

    A[Table API] -- Allocate Instances --> B[PostgREST]
    A -- Allocate Instances --> D[postgres-meta]
    A -- Allocate Instances --> C[Postgres 16]
    B -- RESTful API for data --> C
    D -- RESTful API for managing Postgres --> C
  end
  S -- `/table` Endpoint --> A
```




