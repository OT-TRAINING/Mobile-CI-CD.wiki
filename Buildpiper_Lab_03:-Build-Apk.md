# Build Apk

As test cases have been passed, we are ready to build our Apk.

Prerequisites

- Team-Application

- Job Template

- Setup Service

## Let's Begin

In this section of the lab, we'll add the build apk step.

**Step 1:-** Click on your teamname application then go to `Job Templates` and click on `Edit` button.

![Screenshot 2023-07-19 193120](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/d1eb9a69-64c0-4848-a949-bd65c5d602ca)&nbsp;

**Step 2:-** Add the build apk step in your job template and `Save` it.

- flutter build-apk: We are using it for building our apk package. For configuring it, edit the step:

INSTRUCTION: build apk<br />
WORKSPACE: /bp/workspace<br />
PUB_CACHE: /bp/workspace/.pub-cache<br />

**Note:-** Follow the below image for rearranging the step.

![Screenshot 2023-07-21 134511](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/46275eb4-4209-4356-bb6b-97cc9aafd7e0)

**Step 3:-** Now trigger the build.

## Hurrayy!!! Successfully Triggered.....