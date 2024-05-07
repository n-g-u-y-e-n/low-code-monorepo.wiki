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
POST /projects/:projectId/manage/databases
```
- AuthZ: Bearer Token

- Sample Response: `201 Created`

### List Tables

```http
GET /projects/:projectId/manage/tables
```

- AuthZ: `Bearer Token`
- Sample Response:

```json
[
    {
        "tid": "b6f604ae-0646-455b-b583-23a1f90a52e8",
        "name": "Test4",
        "columns": [
            {
                "id": "l4uSZpXMvsQGil35vhDKAm",
                "name": "OfString",
                "type": "string"
            },
            {
                "id": "eE8ol2L9zVRG1lcbuq5F93",
                "name": "OfMoney",
                "type": "currency"
            },
            {
                "id": "M9D8ekCXnogkbX1K5PeSDJ",
                "name": "OfBool",
                "type": "boolean"
            },
            {
                "id": "evgVgfnJAnM9N7GsygVXwr",
                "name": "OfDate",
                "type": "date"
            },
            {
                "id": "ZThUNLC5uaMQJmeUAwpoHr",
                "name": "OfInt",
                "type": "integer"
            },
            {
                "id": "AKlCjMCn5vf5FiNdKEgt9U",
                "name": "OfDateTime",
                "type": "datetime"
            },
            {
                "id": "oKysH8nEwjmLpjoFlLPgVB",
                "name": "OfTime",
                "type": "time"
            }
        ]
    },
    {
        "tid": "5c2089c6-8eee-4041-9b3e-f5cb8d90ab49",
        "name": "Test5",
        "columns": [
            {
                "id": "RtxebQp6HBiCSaxBLxQ8Se",
                "name": "OfString",
                "type": "string"
            },
            {
                "id": "fXkE24lBtaSyoME8ja5HNE",
                "name": "OfMoney",
                "type": "currency"
            },
            {
                "id": "mljZy7aLlxw7a43tqVLQaV",
                "name": "OfBool",
                "type": "boolean"
            },
            {
                "id": "ciwu88RKiaFqUnVBtDy4lt",
                "name": "OfDate",
                "type": "date"
            },
            {
                "id": "QMsDDy5JfK517KqbnC4tc6",
                "name": "OfInt",
                "type": "integer"
            },
            {
                "id": "cD7goQheeKQfwlltHTnJ2k",
                "name": "OfDateTime",
                "type": "datetime"
            },
            {
                "id": "oGRMDQb9xFRmuDJFMP1cQC",
                "name": "OfTime",
                "type": "time"
            }
        ]
    }
]
```

### Create Table

```http
POST /projects/:projectId/manage/tables
Content-Type: application/json

    {
        "table": {
            "name": "Test7",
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
                },
                {
                    "name": "OfLink",
                    "type": "link",
                    "reference": {
                         "table_id": "b6f604ae-0646-455b-b583-23a1f90a52e8",
                         "column_id": "bpGunFLMaxeFv9UMnZCKUK"
                    }
                }
            ]
        }
    }

```

- AuthZ: `Bearer Token`

- Sample Response:

```json
{
    "tid": "137200fe-001a-490e-8597-e4c43c68755a",
    "name": "Test6",
    "columns": [
        {
            "id": "CFndXl1p5kMy7aLM6F4BQs",
            "name": "OfString",
            "type": "string"
        },
        {
            "id": "FvFEXD9luCCBzaUhgEu2BA",
            "name": "OfMoney",
            "type": "currency"
        },
        {
            "id": "gk6VnJrK9ip5u6dJwrszt8",
            "name": "OfBool",
            "type": "boolean"
        },
        {
            "id": "d2ejBRbx6b8GeBd4ZAxEhG",
            "name": "OfDate",
            "type": "date"
        },
        {
            "id": "kH1Lmo9V57klv6x7KMEaGG",
            "name": "OfInt",
            "type": "integer"
        },
        {
            "id": "lJGLa1h719zwECvG8jUeJB",
            "name": "OfDateTime",
            "type": "datetime"
        },
        {
            "id": "NJz8XVakvTTCLlo6DRGxi5",
            "name": "OfTime",
            "type": "time"
        },
        {
            "id": "DZlxi8GQxlVJMUTXXze9iP",
            "name": "OfLink",
            "type": "link",
            "reference": {
                "table_id": "b6f604ae-0646-455b-b583-23a1f90a52e8",
                "column_id": ""
            }
        }
    ]
}
```

### Delete Table

```http
DELETE /projects/:projectId/manage/tables
```

- AuthZ: `Bearer Token`
- Sample Response: `201`

## Managing Table

### Query Table

```http
POST /projects/:projectsId/tables/:tablesId/query
```

- AuthZ: `Bearer Token`
- Sample Request:

```json
{
    "sql": "( \"AKlCjMCn5vf5FiNdKEgt9U\" = ? )",
    "params": [
    "2024-06-02T15:40:03"
    ]
}
```

- Sample Repsonse:

```json
{
    "columns": [
        {
            "id": "id",
            "name": "id",
            "type": "integer"
        },
        {
            "id": "l4uSZpXMvsQGil35vhDKAm",
            "name": "l4uSZpXMvsQGil35vhDKAm",
            "type": "string"
        },
        {
            "id": "eE8ol2L9zVRG1lcbuq5F93",
            "name": "eE8ol2L9zVRG1lcbuq5F93",
            "type": "currency"
        },
        {
            "id": "M9D8ekCXnogkbX1K5PeSDJ",
            "name": "M9D8ekCXnogkbX1K5PeSDJ",
            "type": "boolean"
        },
        {
            "id": "evgVgfnJAnM9N7GsygVXwr",
            "name": "evgVgfnJAnM9N7GsygVXwr",
            "type": "date"
        },
        {
            "id": "ZThUNLC5uaMQJmeUAwpoHr",
            "name": "ZThUNLC5uaMQJmeUAwpoHr",
            "type": "integer"
        },
        {
            "id": "AKlCjMCn5vf5FiNdKEgt9U",
            "name": "AKlCjMCn5vf5FiNdKEgt9U",
            "type": "datetime"
        },
        {
            "id": "oKysH8nEwjmLpjoFlLPgVB",
            "name": "oKysH8nEwjmLpjoFlLPgVB",
            "type": "time"
        }
    ],
    "rows": [
        [
            "1",
            "John Doe",
            "15000",
            "true",
            "2024-06-02 00:00:00",
            "2",
            "2024-06-02 15:40:03",
            "15:04:03"
        ],
        [
            "2",
            "John Doe",
            "15000.532",
            "true",
            "2024-06-02 00:00:00",
            "2",
            "2024-06-02 15:40:03",
            "15:04:03"
        ]
    ]
}
```

### Insert Rows

```http
POST /projects/:projectId/tables/:tableId/rows
```

- AuthZ: `Bearer Token`

- Sample Request:

```json
{
    "rows": [
        {
            "l4uSZpXMvsQGil35vhDKAm": "John Doe",
            "eE8ol2L9zVRG1lcbuq5F93": "15000.532",
            "M9D8ekCXnogkbX1K5PeSDJ": "true",
            "evgVgfnJAnM9N7GsygVXwr": "2024-06-02",
            "ZThUNLC5uaMQJmeUAwpoHr": "2",
            "AKlCjMCn5vf5FiNdKEgt9U": "2024-06-02 15:40:03",
            "oKysH8nEwjmLpjoFlLPgVB": "15:04:03"
            "UgQ8qsw7iND4ASz2AUqydT": "[1,2,3]"
        }
    ]
}
```
- Sample Response:

```http
201 Created
```


### Update Rows

```http
PATCH /projects/:projectId/tables/:tableId/rows
Content-Type: application/json
[
    {
        "id": "1",
        "values": {
            "J765hgN9ckKff3zD2tbmLf": "15000",
            "J1hMDE3HoFNJp7ULAcGoKU": "John Loe"
        }
    },
    {
        "id": "3",
        "values": {
            "J765hgN9ckKff3zD2tbmLf": "260000",
            "J1hMDE3HoFNJp7ULAcGoKU": "John Loe"
        }
    }
]
```

- Sample Response: `201 Created`


### Delete Rows

```http
DELETE /projects/:projectId/tables/:tableId/rows
Content-Type: application/json
{
    "ids": [
        1,
        3
    ]
}
```

- Sample Response: `201 Created`

### Create Columns

```http
POST /projects/:projectId/tables/:tableId/columns

Content-Type: application/json

{
    "columns": [
        {
            "name": "Aasa",
            "type": "currency"
        },
        {
            "name": "Ad",
            "type": "datetime"
        }
    ]
}
```

- Sample Response:

```json
{
    "name": "Test4",
    "columns": [
        {
            "id": "l4uSZpXMvsQGil35vhDKAm",
            "name": "OfString",
            "type": "string"
        },
        {
            "id": "eE8ol2L9zVRG1lcbuq5F93",
            "name": "OfMoney",
            "type": "currency"
        },
        {
            "id": "M9D8ekCXnogkbX1K5PeSDJ",
            "name": "OfBool",
            "type": "boolean"
        },
        {
            "id": "evgVgfnJAnM9N7GsygVXwr",
            "name": "OfDate",
            "type": "date"
        },
        {
            "id": "ZThUNLC5uaMQJmeUAwpoHr",
            "name": "OfInt",
            "type": "integer"
        },
        {
            "id": "AKlCjMCn5vf5FiNdKEgt9U",
            "name": "OfDateTime",
            "type": "datetime"
        },
        {
            "id": "oKysH8nEwjmLpjoFlLPgVB",
            "name": "OfTime",
            "type": "time"
        },
        {
            "id": "jXTspQroei5fw74KCPxol6",
            "name": "Aasa",
            "type": "currency"
        },
        {
            "id": "FQTPwzkfEtQ2hD6wZN3CFJ",
            "name": "Ad",
            "type": "datetime"
        }
    ]
}
```

### Delete Columns

```http
DELETE /projects/:projectId/tables/:tableId/columns

Content-Type: application/json

{
    "ids": [
        "Ns9JnseqvaUx88MtZ1pLVx"
    ]
}

```

- Sample Response: `201 Created`


