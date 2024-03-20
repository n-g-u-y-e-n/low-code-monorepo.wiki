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
