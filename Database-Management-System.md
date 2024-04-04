# Problem & Solution
- Approach: User per schema
- We need to manage the Postgres instance itself (Create Table, Create Role,...) --> Use postgres-meta
- PostgREST can expose each schema data (per user data).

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
    A -- /pg Endpoint --> D[postgres-meta]
    A -- /rest/:schema --> B
    B -- Expose RESTful API for data --> C[Postgres 16]
    D -- RESTful API for managing Postgres --> C
  end
  S -- `/table` Endpoint --> A
```




