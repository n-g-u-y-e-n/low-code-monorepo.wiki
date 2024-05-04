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

## Operator

| Operator            | SQL                   |
| ------------------- | --------------------- |
| =                   | =                     |
| !=                  | !=                    |
| >                   | >                     |
| <                   | <                     |
| >=                  | >=                    |
| <=                  | <=                    |
| contains            | LIKE '%char%'         |
| begins with         | LIKE 'char%'          |
| ends with           | LIKE '%char'          |
| does not contain    | not LIKE '%char%'     |
| does not begin with | not LIKE 'char%'      |
| does not end with   | not LIKE '%char'      |
| in                  | IN (p1, p3)           |
| not in              | not IN (p1, p3)       |
| between             | BETWEEN p1 and p3     |
| not                 | not BETWEEN p1 and p3 |

## Join Table

- **and**, **or**

## Example

- Query SQL like

```sql
(TABLE1.firstName like 'John%' and (TABLE2.age = '22' or TABLE2.isMusician = TRUE))
```

```json
{
  "combinator": "and",
  "not": false,
  "rules": [
    {
      "field": "TABLE1.firstName",
      "operator": "beginsWith",
      "valueSource": "value",
      "value": "John"
    },
    {
      "rules": [
        {
          "field": "TABLE2.age",
          "operator": "=",
          "valueSource": "value",
          "value": "22"
        },
        {
          "field": "TABLE2.isMusician",
          "operator": "=",
          "valueSource": "value",
          "value": true
        }
      ],
      "combinator": "or",
      "not": false
    }
  ],
  "groupBy": "",
  // other fields if needed
  ...
}
```

- Fields format: `TABLENAME.columnId`


# API Spec

## Managing Database

### Create Database

```http
POST /projects/:projectId/manage/tables
```
- AuthZ: Bearer Token
- Sample Payload (`application/json`):

```json
{
    "table": {
        "name": "Test4",
        "columns": [
            {
                "name": "OfString",
                "type": "string"
            },
            {
                "name": "OfMoney",
                "type": "currency"
            },
            {
                "name": "OfBool",
                "type": "boolean"
            },
            {
                "name": "OfDate",
                "type": "date"
            },
            {
                "name": "OfInt",
                "type": "integer"
            },
            {
                "name": "OfDateTime",
                "type": "datetime"
            },
            {
                "name": "OfTime",
                "type": "time"
            }
        ]
    }
}
```

- Sample Response:

  - 201 Created:

```json



```

### List Tables



### Create Table
### Delete Table


## Managing Table

### Query Table


### Insert Rows
### Update Rows
### Delete Rows

### Create Columns
### Delete Columns

