Wouldn't be that great to lint and test our code first before building our Apk.

Prerequisites

- Successful completion of Lab 4

Let's Begin

In this section of the lab, we'll add the test step for our application.

**Step 1:-** Click on your teamname application then go to `Job Templates` and click on `Edit` button.

![Screenshot 2023-07-19 193120](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/d1eb9a69-64c0-4848-a949-bd65c5d602ca)&nbsp;

**Step 2:-** Add the `flutter step` in your job template.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/54a420b9-9848-4473-80e7-f5a54b7110c2)&nbsp;

## Linting

Linting is the process of analyzing and checking source code for potential errors, bugs, or stylistic issues.

- Select the `analyze` from the drop down and then `Save` it.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/d4fc066d-cc1d-4dd8-b4d7-3a9a01ffe31e)&nbsp;

**Step 3:-** Add another `flutter step` in your job template.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/54a420b9-9848-4473-80e7-f5a54b7110c2)&nbsp;

## Unit Test

Unit testing is a software testing technique that involves testing individual units or components of a software application in isolation.

- Select the `test -v` from the drop down and then `Save` it.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/cae3bdeb-a417-4057-b9dd-43d008a65c36)&nbsp;

**Note:-** Make sure that we are following the below sequence for rearranging the step. After Gitleaks we should have:

- pub get

- analyze

- test -v

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/6306ac6a-5c80-450a-8402-8fb6723ebc0b)&nbsp;


For arranging it, click on `View Step`.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/3d8f2633-8bac-414c-bdcf-129b4a9c5e13)&nbsp;

See the instruction for differentiating every flutter step.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/fd8e4cd9-7e1d-4d3f-baa3-b0420816ae2c)&nbsp;

**Step 4:-** Now trigger the build.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/352e4cde-ff56-482a-90b9-5d82bb4c619e)&nbsp;

Hurrayy!!! Successfully Test Job Triggered.....