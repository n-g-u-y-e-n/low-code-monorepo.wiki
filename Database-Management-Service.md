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

### Per Database/Project Preconfigured Tables

![image](https://github.com/nguyendhst/low-code-monorepo/assets/51743767/2e54d591-3d73-46eb-952d-4d9138365a20)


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

### Get Table Info
```http
GET /projects/:projectId/manage/tables/:tableId
```

- AuthZ: `Bearer Token`
- Sample Response:

```json
{
    "tid": "mqmzwblmxi3",
    "name": "campaign___participants",
    "label": "Campaign Participants",
    "columns": [
        {
            "id": "cxjcw85ncos",
            "name": "id",
            "label": "id",
            "type": "primary_key"
        },
        {
            "id": "cdsmmk7esgp",
            "name": "name",
            "label": "Name",
            "type": "string"
        },
        {
            "id": "cj99pzkmp6t",
            "name": "phone___number",
            "label": "Phone Number",
            "type": "string"
        },
        {
            "id": "cpw5wafg6hx",
            "name": "survey____spending",
            "label": "Survey - Spending",
            "type": "string"
        },
        {
            "id": "cogydb45mnu",
            "name": "link___to___feedback",
            "label": "Link To Feedback",
            "type": "link"
        }
    ],
    "mm": false
}
```

### List Tables

```http
GET /projects/:projectId/manage/tables
```

- AuthZ: `Bearer Token`
- Sample Response:

```json
[
    {
        "tid": "mqmzwblmxi3",
        "name": "campaign___participants",
        "label": "Campaign Participants",
        "columns": [
            {
                "id": "cxjcw85ncos",
                "name": "id",
                "label": "id",
                "type": "primary_key"
            },
            {
                "id": "cdsmmk7esgp",
                "name": "name",
                "label": "Name",
                "type": "string"
            },
            {
                "id": "cj99pzkmp6t",
                "name": "phone___number",
                "label": "Phone Number",
                "type": "string"
            },
            {
                "id": "cpw5wafg6hx",
                "name": "survey____spending",
                "label": "Survey - Spending",
                "type": "string"
            },
            {
                "id": "cogydb45mnu",
                "name": "link___to___feedback",
                "label": "Link To Feedback",
                "type": "link"
            }
        ],
        "mm": false
    },
    {
        "tid": "mcth4ale8v5",
        "name": "campaign___feedback",
        "label": "Campaign Feedback",
        "columns": [
            {
                "id": "cgt2hibgwdb",
                "name": "id",
                "label": "id",
                "type": "primary_key"
            },
            {
                "id": "cduupahle5q",
                "name": "name",
                "label": "Name",
                "type": "string"
            },
            {
                "id": "cf5oxgag7hi",
                "name": "phone___number",
                "label": "Phone Number",
                "type": "string"
            },
            {
                "id": "cepe59efwn5",
                "name": "comments",
                "label": "Comments",
                "type": "string"
            },
            {
                "id": "cnzow1qbkgb",
                "name": "campaign___participants_cxh7wvcuvsy",
                "label": "Campaign Participants",
                "type": "link"
            }
        ],
        "mm": false
    }
]
```

### Create Table

> [!CAUTION]
> Do not create link column in Create Table request, they are meant to be created individually.

```http
POST /projects/:projectId/manage/tables
Content-Type: application/json

     {
        "table": {
            "label": "Campaign Participants",
            "columns": [
                {
                    "label": "Name",
                    "type": "string"
                },
                {
                    "label": "Phone Number",
                    "type": "string"
                },
                {
                    "label": "Survey - Spending",
                    "type": "string"
                }
            ]
        }
    }

```

- AuthZ: `Bearer Token`

- Sample Response:

```json
{
    "tid": "mcth4ale8v5",
    "name": "campaign___feedback",
    "label": "Campaign Feedback",
    "columns": [
        {
            "id": "cgt2hibgwdb",
            "name": "id",
            "label": "id",
            "type": "primary_key"
        },
        {
            "id": "cduupahle5q",
            "name": "name",
            "label": "Name",
            "type": "string"
        },
        {
            "id": "cf5oxgag7hi",
            "name": "phone___number",
            "label": "Phone Number",
            "type": "string"
        },
        {
            "id": "cepe59efwn5",
            "name": "comments",
            "label": "Comments",
            "type": "string"
        }
    ],
    "mm": false
}
```

### Delete Table
> [!WARNING]
> Not refactored in the new version. May not work correctly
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
    "sql": "( name = ? )",
    "params": [
        "John Doeeew"
    ]
}
```

- Sample Repsonse:

```json
{
    "data": [
        {
            "id": 13,
            "link___to___feedback": {
                "count": 1,
                "children_table": "abc",
                "children_ids": [
                    1
                ]
            },
            "name": "John Doeeew",
            "phone___number": "00333311111",
            "survey____spending": "160000"
        },
        {
            "id": 15,
            "link___to___feedback": {
                "count": 2,
                "children_table": "abc",
                "children_ids": [
                    1,
                    6
                ]
            },
            "name": "John Doeeew",
            "phone___number": "00333311111",
            "survey____spending": "160000"
        }
    ],
    "pageInfo": {
        "totalCount": 2
    }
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
            "name": "John Doeeew",
            "phone___number": "00333311111",
            "survey____spending": "160000",
            "link___to___feedback": "[1,6]"
        }
    ]
}```
- Sample Response:

```http
201 Created
```


### Update Rows

```http
PATCH /projects/:projectId/tables/:tableId/rows
Content-Type: application/json
{
    "data": [
        {
            "id": "13",
            "name": "John Doe12",
            "link___to___feedback": "[1,2,3]"
        }
    ]
}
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
            "label": "Link To Feedback",
            "type": "link",
            "reference": {
                "table_id": "mcth4ale8v5"
            }
        }
    ]
}
```

- Sample Response:

```json
{
    "tid": "mqmzwblmxi3",
    "name": "campaign___participants",
    "label": "Campaign Participants",
    "columns": [
        {
            "id": "cxjcw85ncos",
            "name": "id",
            "label": "id",
            "type": "primary_key"
        },
        {
            "id": "cdsmmk7esgp",
            "name": "name",
            "label": "Name",
            "type": "string"
        },
        {
            "id": "cj99pzkmp6t",
            "name": "phone___number",
            "label": "Phone Number",
            "type": "string"
        },
        {
            "id": "cpw5wafg6hx",
            "name": "survey____spending",
            "label": "Survey - Spending",
            "type": "string"
        },
        {
            "id": "cogydb45mnu",
            "name": "link___to___feedback",
            "label": "Link To Feedback",
            "type": "link"
        }
    ],
    "mm": false
}
```

### Delete Columns

> [!CAUTION]
> Not refactored in new version. Will not work.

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


