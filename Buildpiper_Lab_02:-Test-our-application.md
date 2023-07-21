# Test our Application

Wouldn't be that great to test our code first before building our Apk.

Prerequisites

- Team-Application

- Job Template

- Setup Service

## Let's Begin

In this section of the lab, we'll create the test step for our application.

**Step 1:-** Click on your teamname application then go to `Job Templates` and click on `Edit` button.

![Screenshot 2023-07-19 193120](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/d1eb9a69-64c0-4848-a949-bd65c5d602ca)&nbsp;

**Step 2:-** Add the test step in your job template and `Save` it.

- flutter test: We are using it to test our apk package. For configuring it, edit the step:

INSTRUCTION: build apk<br />
WORKSPACE: /bp/workspace<br />
PUB_CACHE: /bp/workspace/.pub-cache<br />

**Note:-** Follow the below image for rearranging the step.

![Screenshot 2023-07-21 133611](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/80a90eca-06d0-4fbf-b3fd-cb4c4cda919d)

**Step 3:-** Now trigger the build.

## Hurrayy!!! Successfully Test Job Triggered.....