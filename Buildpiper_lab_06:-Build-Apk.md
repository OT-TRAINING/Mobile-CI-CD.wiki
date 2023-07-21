As we have successfully tested our Apk, Let's generate the artifact.

Prerequisites

- Successful completion of Lab 05.

## Let's Begin

In this section of the lab, we'll add the build step for our application.

**Step 1:-** Click on your teamname application then go to `Job Templates` and click on `Edit` button.

![Screenshot 2023-07-19 193120](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/d1eb9a69-64c0-4848-a949-bd65c5d602ca)&nbsp;

**Step 2:-** Add the `flutter step` in your job template.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/54a420b9-9848-4473-80e7-f5a54b7110c2)&nbsp;

## Build Apk

- Select the `build apk` from the drop down and then `Save` it.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/f91d35af-85ce-4718-8b88-d20378ceab97)&nbsp;

Automatically, it has been added at the last after `test -v` step. Even, you can verify it by clicking on `View Step` as well.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/6a97d8d0-3708-4827-a7bd-ab1a4c3bdd1f)&nbsp;

**Step 3:-** Now trigger the build.

![Screenshot 2023-07-21 234632](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/ccf13039-3d99-4fab-af22-2dca9f1e9b92)

Hurrayy!!! We have build our apk successfully....