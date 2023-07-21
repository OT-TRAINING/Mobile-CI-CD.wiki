## Apk Publishing
Now we have generated the apk file lets publish that in our workspace

Prerequisites

- Successful completion of lab 6.

**Step 1:-** Go to Your `Job Template`. Click on `Edit` Icon and then click on `Add Step`.

![Screenshot 2023-07-22 004228](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/737bc444-c9f5-4a8b-9608-4f203eadf5b6)&nbsp;

**Step 2:-** Search for `Workspace_Publisher`. Add the Workspace_Publisher steps in our job template.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/e81015dc-2f88-412f-b3c5-443c8d2f6161)

**Step 3:-** Let's configure the Workspace_Publisher Step and to do so add the following instructions and click on Save.
```
FOLDER_TO_BE_COPIED=build/app/outputs/flutter-apk/app-release.apk
```
![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/ce69b2da-148c-4d7a-a1d1-1aa893c2d00c)

**Step 4:-** Search for `Slack Notify` and add the Slack Notify steps in our job template.

Slack Notify: We are using it for notification.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/a1db52a2-6a5f-4681-b13b-28af25c12dda)&nbsp;

**Step 5:-** Let's configure the Slack Notify step and to do so add the following instructions. For adding new variables click on Add Custom Variable and then click on `Save`.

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

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/1f8eb2fe-38a4-4ef5-af77-d81b3bf65602)&nbsp;

After saving the steps. Your Job template would look like this.

![Screenshot 2023-07-22 003926](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/610654d5-de45-4ab0-b019-a365fd05e520)&nbsp;

**Step 4:-** Now trigger the build.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/6acf62b4-6369-4190-bf2b-1e6cb374ddc6)&nbsp;

**Step 5:-** Let's see the published Artifact. Go to `Service Overview` and click on `workspace`.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/2d00ebc2-2a0e-4a45-84a8-120d56b88986)&nbsp;

**Here you can see the Published apk**

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/f3b00bd4-b95a-4067-96ff-9499135e0884)&nbsp;

**WooHoo!!! Lab Successfully Completed....**