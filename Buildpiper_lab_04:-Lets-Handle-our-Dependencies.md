In our Previous Lab we have secured our codebase Now in this lab lets Handle our Dependencies...

Prerequisites for this Lab:-

- Successful completion of lab 3.

**What do we mean by Dependencies?**

A software dependency is a relationship between software components where one component relies on the other to work properly. For example, if a software application uses a library to query a database, the application depends on that library.

## Let's Begin

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/d8ecf8ff-2396-474f-9325-25db266dd9bd)


In this section of the lab, we'll publish our Apk in workspace.

**Step 1:-** Click on your teamname application then go to `Job Templates` and click on `Edit` button.

![Screenshot 2023-07-19 193120](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/d1eb9a69-64c0-4848-a949-bd65c5d602ca)&nbsp;

**Step 2:-** Add the step in your job template and `Save` it.

- workspace publisher: We are using it for publishing the workspace. For configuring it, edit the step:
```
SLEEP_DURATION: 5s

EXECUTION_DIR: /bp/execution_dir

FOLDER_TO_BE_COPIED: build/app/outputs/flutter-apk/app-release.apk

WORKSPACE: /bp/workspace
```

- Slack Notify: We are using it for notification.

```
BODY: {     "blocks": [         {             "type": "divider"         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "Your build has been *{{LAST_ACTIVITY_SUB_TASK_STATUS}}*"             }         },         {             "type": "divider"         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*Build Status*"             }         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*Service Name*: {{COMPONENT_NAME}}"             }         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*Service Environment*: {{PROJECT_ENV_NAME}}"             }         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*Task Status*: {{LAST_ACTIVITY_SUB_TASK_STATUS}}"             }         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*Image Tag*: {{BUILD_IMAGE_NAME}}:{{BUILD_REPOSITORY_TAG}}"             }         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*View Logs*"             },             "accessory": {                 "type": "button",                 "text": {                     "type": "plain_text",                     "text": "Click Here",                     "emoji": true                 },                 "value": "click_me_123",                 "url": "{{DNS_URI}}/logs?global_task_id={{GLOBAL_TASK_ID}}",                 "action_id": "button-action"             }         }     ] }
{     "blocks": [         {             "type": "divider"         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "Your build has been *{{LAST_ACTIVITY_SUB_TASK_STATUS}}*"             }         },         {             "type": "divider"         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*Build Status*"             }         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*Service Name*: {{COMPONENT_NAME}}"             }         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*Service Environment*: {{PROJECT_ENV_NAME}}"             }         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*Task Status*: {{LAST_ACTIVITY_SUB_TASK_STATUS}}"             }         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*Image Tag*: {{BUILD_IMAGE_NAME}}:{{BUILD_REPOSITORY_TAG}}"             }         },         {             "type": "section",             "text": {                 "type": "mrkdwn",                 "text": "*View Logs*"             },             "accessory": {                 "type": "button",                 "text": {                     "type": "plain_text",                     "text": "Click Here",                     "emoji": true                 },                 "value": "click_me_123",                 "url": "{{DNS_URI}}/logs?global_task_id={{GLOBAL_TASK_ID}}",                 "action_id": "button-action"             }         }     ] }​

SLACK_HOOK_URL: <Enter your Incoming Webhook URL>

DNS_URI: https://app.buildpiper.io

COMPONENT_NAME: $COMPONENT_NAME

BUILD_IMAGE_NAME: BUILD_IMAGE_NAME

PROJECT_ENV_NAME: $PROJECT_ENV_NAME

BUILD_REPOSITORY_TAG: BUILD_REPOSITORY_TAG

LAST_ACTIVITY_SUB_TASK_STATUS: $LAST_ACTIVITY_SUB_TASK_STATUS
```

**Note:-** Follow the below image for rearranging the step.

![Screenshot 2023-07-21 183859](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/e757e01a-5001-4aa9-bcbe-df9d45d4be0e)&nbsp;

**Step 3:-** Now trigger the build.

## Bravo!!! Successfully Apk Published.....