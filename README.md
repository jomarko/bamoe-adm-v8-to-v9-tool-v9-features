# BAMOE Active Data Migration (ADM) v8 to v9 Tool - v9 features

This is project for creating v9 process instances using a JSON representaion of the process instance

## Build v9 features

```sh
mvn clean install
```

## Precondition to use v9 features
Currently this PoC support only Quarkus BAMOE Business Service.

Add the following dependency to your BAMOE v9 Business Service Project.

```xml
<dependency>
  <groupId>com.bamoe.adm</groupId>
  <artifactId>adm-8-9-tool-v9-features</artifactId>
  <version>1.0.0-SNAPSHOT</version>
</dependency>
```

## Sample v9 Process Instance creation for `approval.bpmn`

```sh
curl -X 'POST' \
  'http://localhost:8080/management/processes/my-approval-service.approval/instances/json' \
  -H 'accept: */*' \
  -H 'Content-Type: application/json' \
  -d '{
  "processType": "BPMN",
  "processId": "my-approval-service.approval",
  "id": "ba9a5e12-82ca-484a-88fd-e5aacf6aaa9f",
  "description": "approval",
  "state": 1,
  "startDate": "1768307695303",
  "signalCompletion": true,
  "sla": {
    "slaCompliance": 0
  },
  "context": {
    "variable": [
      {
        "name": "approval",
        "dataType": "java.lang.Boolean",
        "value": {
          "@type": "type.googleapis.com/google.protobuf.BoolValue",
          "value": true
        }
      }
    ],
    "nodeInstance": [
      {
        "id": "e157d7ed-8673-4e45-8f52-07bff1a7abf5",
        "nodeId": "_322AEDA9-2F4C-47D3-A5AF-9D91F070F97B",
        "content": {
          "@type": "type.googleapis.com/org.jbpm.flow.serialization.protobuf.WorkItemNodeInstanceContent",
          "workItemId": "6f1318b7-6563-4a01-9e07-a915fd0cc849",
          "state": 1,
          "variable": [
            {
              "name": "ActorId",
              "dataType": "java.lang.String",
              "value": {
                "@type": "type.googleapis.com/google.protobuf.StringValue",
                "value": "rhpamAdmin"
              }
            },
            {
              "name": "NodeName",
              "dataType": "java.lang.String",
              "value": {
                "@type": "type.googleapis.com/google.protobuf.StringValue",
                "value": "Task"
              }
            },
            {
              "name": "Skippable",
              "dataType": "java.lang.String",
              "value": {
                "@type": "type.googleapis.com/google.protobuf.StringValue",
                "value": "false"
              }
            },
            {
              "name": "TaskName",
              "dataType": "java.lang.String",
              "value": {
                "@type": "type.googleapis.com/google.protobuf.StringValue",
                "value": "Task"
              }
            },
            {
              "name": "UNIQUE_TASK_ID",
              "dataType": "java.lang.String",
              "value": {
                "@type": "type.googleapis.com/google.protobuf.StringValue",
                "value": "_322AEDA9-2F4C-47D3-A5AF-9D91F070F97B"
              }
            }
          ],
          "phaseId": "activate",
          "phaseStatus": "Activated",
          "name": "Human Task",
          "startDate": "1768307695317",
          "actualOwner": "rhpamAdmin",
          "externalReferenceId": "a8c6e9b9-b351-48f4-891c-103daf1bb3cc"
        },
        "level": 1,
        "triggerDate": "1768307695317",
        "sla": {
          "slaCompliance": 0
        },
        "retrigger": false
      }
    ],
    "iterationLevels": [
      {
        "id": "_322AEDA9-2F4C-47D3-A5AF-9D91F070F97B",
        "level": 1
      }
    ]
  },
  "completedNodeIds": [
    "_62494758-8676-4472-972C-8C1C1EB42760"
  ],
  "processVersion": "1.0"
}'
```

## Sample v9 Process Instance JSON retrieval for `approval.bpmn`
Use real process instance ID

```sh
curl -X 'GET' \
  'http://localhost:8080/management/processes/my-approval-service.approval/instances/ba9a5e12-82ca-484a-88fd-e5aacf6aaa9f/json' \
  -H 'accept: */*'
```