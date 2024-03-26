## General
- Programming language: Go
- Core engine: SHAR
- Communication & durable execution: NATS

### Launch workflow

#### API Spec

| Mode 	| Endpoint                              	|
|:----:	|---------------------------------------	|
|  Dev 	| POST http://localhost:80/workflow/workflow 	|
| Prod 	| POST https://workflow.yalc.live/workflow    	|

- Payload `application/json`

|        Name        	| Required 	|  Type  	|                                        Description                                        	|
|:------------------:	|:--------:	|:------:	|:-----------------------------------------------------------------------------------------:	|
|     workflow_id    	|    Yes   	| string 	| Process ID of the initial process (in case of multiple process (i.e bpmn:collaboration))  	|
| process_definition 	|    Yes   	| string 	|                               base64 encoded bpmn definition                              	|
|  variable_mapping  	|    Yes   	| string 	|    base64 encoded variable mapping for some global variables (e.g _globalContext_user)    	|


- Response


|        Name        	| Required 	|  Type  	|                                        Description                                        	|
|:------------------:	|:--------:	|:------:	|:-----------------------------------------------------------------------------------------:	|
|     process_instance_id    	|    Yes   	| string 	| Instance id of the executing process     	|
| workflow_id 	|    Yes   	| string 	|                               Process ID for correlation                          	|


### Workflow Tracking

#### Technical Approach
- Current approach is traditional polling with normal XHR requests, since execution status is only requested as user navigate to Status view.
- Sample response:
```json
{
  "workflow_id": "2eD2m4u8rAhJMAY1zMmYKAwn1ot",
  "current_node": "Activity_10efrd7",
  "health": "healthy",
  "logs": [
    {
      "id": "Activity_0klp94o",
      "subject": "WORKFLOW.default.State.Job.Execute.ServiceTask.3QQ36JkOoFFqk8oJOmYgRzteYMcuvA7100o3unGRB0c",
      "received": "2024-03-26T10:49:44.052121703+07:00",
      "payload": ""
    },
    {
      "id": "Activity_0klp94o",
      "subject": "WORKFLOW.default.State.Job.Complete.ServiceTask",
      "received": "2024-03-26T10:49:44.085036935+07:00",
      "payload": ""
    },
    {
      "id": "Activity_10efrd7",
      "subject": "WORKFLOW.default.State.Job.Execute.ServiceTask.3QQ36JkOoFFqk8oJOmYgRzteYMcuvA7100o3unGRB0c",
      "received": "2024-03-26T10:49:44.23079726+07:00",
      "payload": ""
    },
    {
      "id": "Activity_10efrd7",
      "subject": "WORKFLOW.default.State.Job.Complete.ServiceTask",
      "received": "2024-03-26T10:49:44.262130913+07:00",
      "payload": ""
    }
  ]
}
```
#### API Spec

| Mode 	| Endpoint                              	        |
|:----:	|---------------------------------------	        |
|  Dev 	| POST http://localhost:80/workflow/:id/logs 	        |
| Prod 	| POST https://workflow.yalc.live/workflow/:id/logs  	|

### User Task

```mermaid
sequenceDiagram
    participant U as User
    participant F as Front-end
    participant B as Back-end

    U ->> F: Create form w/ UI Builder
    U ->> F: Link UI w/ BPMN User Task
    U ->> F: Request execution of Workflow
    Note over F: Gather payload for request to engine
    F ->> B: POST /workflow
    Note over B: When State Machine is at User Task, <br> waits for further request from Front-end
    F ->> B: GET /workflow/:id/logs
    B -->> F: Workflow progress
    Note over F: Update Workflow State
    F -->> U: Prompt user for interaction
    U ->> F: User interact with UI Component <br> linked w/ User Task
    F ->> B: POST /workflow/:taskId/complete
    Note over B: Complete the User Task and continue

```
