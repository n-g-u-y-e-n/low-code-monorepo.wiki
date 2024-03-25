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
  "workflow_id": "2eAohl5GXtQ4eb0iuzd271ZkN7o",
  "current_node": "WORKFLOW.default.State.Job.Complete.ServiceTask",
  "health": "health",
  "logs": [
    {
      "id": "2eAohl5GXtQ4eb0iuzd271ZkN7o",
      "subject": "WORKFLOW.default.State.Job.Execute.ServiceTask.3QQ36JkOoFFqk8oJOmYgRzteYMcuvA7100o3unGRB0c",
      "received": "2024-03-25T15:54:24.364450543+07:00",
      "payload": "\n\u001b2eAohl5GXtQ4eb0iuzd271ZkN7o\u0012\u001b2eAohngqFR1XTBgicWL8KqBN0zB\u001a\u0010Activity_0klp94o\"\u000bserviceTask*\u001b2eAohiIgmGehPxf6CJzxsFP1DQT*\u001b2eAohk7jQnlQjZRJoD0k5cY4gkl*\u001b2eAohoZb8VkjL6DjniJ6032PxkX:\u0007testLogJ\u0000P��還���\u0017Z�\u0001\u0014��\u0004\u0001\u0001\u0004Vars\u0001��\u0000\u0001\f\u0001\u0010\u0000\u0000����\u0000\u0005\u0005range\u0006string\f\u000e\u0000\fSheet1!A1:B2\u0012_localContext_user\u0006string\f\u0018\u0000\u0016mountngubinh@gmail.com\tmyCounter\u0003int\u0004\u0002\u0000\u0004\u0007sheetId\u0006string\f.\u0000,1sHYGqIh0J4KW9Uo9ldYHQqshVkuxYVc4qhVWz3XNnlU\tsheetData\u0006string\f\u0002\u0000\u0000�\u0001\u000fProcess_07ljnhh�\u0001\u000fProcess_07ljnhh�\u0001\u001b2eAohiIgmGehPxf6CJzxsFP1DQT�\u0001+3QQ36JkOoFFqk8oJOmYgRzteYMcuvA7100o3unGRB0c�\u0001700-355e46da4b847a1a22d781950035ed40-0000000000000000-00"
    },
    {
      "id": "2eAohl5GXtQ4eb0iuzd271ZkN7o",
      "subject": "WORKFLOW.default.State.Job.Complete.ServiceTask",
      "received": "2024-03-25T15:54:24.395891668+07:00",
      "payload": "\n\u001b2eAohl5GXtQ4eb0iuzd271ZkN7o\u0012\u001b2eAohngqFR1XTBgicWL8KqBN0zB\u001a\u0010Activity_0klp94o\"\u000bserviceTask*\u001b2eAohiIgmGehPxf6CJzxsFP1DQT*\u001b2eAohk7jQnlQjZRJoD0k5cY4gkl*\u001b2eAohoZb8VkjL6DjniJ6032PxkX:\u0007testLogJ\u0000P��쑄���\u0017Z�\u0001\u0014��\u0004\u0001\u0001\u0004Vars\u0001��\u0000\u0001\f\u0001\u0010\u0000\u0000����\u0000\u0005\u0005range\u0006string\f\u000e\u0000\fSheet1!A1:B2\u0012_localContext_user\u0006string\f\u0018\u0000\u0016mountngubinh@gmail.com\tmyCounter\u0003int\u0004\u0002\u0000\u0004\u0007sheetId\u0006string\f.\u0000,1sHYGqIh0J4KW9Uo9ldYHQqshVkuxYVc4qhVWz3XNnlU\tsheetData\u0006string\f\u0002\u0000\u0000�\u0001\u000fProcess_07ljnhh�\u0001\u000fProcess_07ljnhh�\u0001\u001b2eAohiIgmGehPxf6CJzxsFP1DQT�\u0001+3QQ36JkOoFFqk8oJOmYgRzteYMcuvA7100o3unGRB0c�\u0001700-355e46da4b847a1a22d781950035ed40-0000000000000000-00"
    },
    {
      "id": "2eAohl5GXtQ4eb0iuzd271ZkN7o",
      "subject": "WORKFLOW.default.State.Job.Execute.ServiceTask.3QQ36JkOoFFqk8oJOmYgRzteYMcuvA7100o3unGRB0c",
      "received": "2024-03-25T15:54:24.552848664+07:00",
      "payload": "\n\u001b2eAohl5GXtQ4eb0iuzd271ZkN7o\u0012\u001b2eAohngqFR1XTBgicWL8KqBN0zB\u001a\u0010Activity_10efrd7\"\u000bserviceTask*\u001b2eAohiIgmGehPxf6CJzxsFP1DQT*\u001b2eAohj5XT3DIT9edBsxCAYbuFfv*\u001b2eAohioV3IiSjFtyhkTyEiL90xI:\u0007testLogJ\u0000P���܄���\u0017Z;\u0014��\u0004\u0001\u0001\u0004Vars\u0001��\u0000\u0001\f\u0001\u0010\u0000\u0000%��\u0000\u0001\u0015InputVariable_1nojbl2\u0006string\f\u0002\u0000\u0000�\u0001\u000fProcess_07ljnhh�\u0001\u000fProcess_07ljnhh�\u0001\u001b2eAohiIgmGehPxf6CJzxsFP1DQT�\u0001+3QQ36JkOoFFqk8oJOmYgRzteYMcuvA7100o3unGRB0c�\u0001700-355e46da4b847a1a22d781950035ed40-0000000000000000-00"
    },
    {
      "id": "2eAohl5GXtQ4eb0iuzd271ZkN7o",
      "subject": "WORKFLOW.default.State.Job.Complete.ServiceTask",
      "received": "2024-03-25T15:54:24.596367786+07:00",
      "payload": "\n\u001b2eAohl5GXtQ4eb0iuzd271ZkN7o\u0012\u001b2eAohngqFR1XTBgicWL8KqBN0zB\u001a\u0010Activity_10efrd7\"\u000bserviceTask*\u001b2eAohiIgmGehPxf6CJzxsFP1DQT*\u001b2eAohj5XT3DIT9edBsxCAYbuFfv*\u001b2eAohioV3IiSjFtyhkTyEiL90xI:\u0007testLogJ\u0000P�ǯ�����\u0017Z;\u0014��\u0004\u0001\u0001\u0004Vars\u0001��\u0000\u0001\f\u0001\u0010\u0000\u0000%��\u0000\u0001\u0015InputVariable_1nojbl2\u0006string\f\u0002\u0000\u0000�\u0001\u000fProcess_07ljnhh�\u0001\u000fProcess_07ljnhh�\u0001\u001b2eAohiIgmGehPxf6CJzxsFP1DQT�\u0001+3QQ36JkOoFFqk8oJOmYgRzteYMcuvA7100o3unGRB0c�\u0001700-355e46da4b847a1a22d781950035ed40-0000000000000000-00"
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
