# Build Apk
Before proceeding for Apk build, it is a must to have the job template.

## Let's Begin
In this section we will create the job template. 

**Step 1:-** Use provided Buildpiper credentials to `Sign In`.

![Screenshot 2023-07-19 191106](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/a5291baf-725c-40dd-9828-f7f4c9b3d542)&nbsp;

**Step 2:-** Click on your teamname application then go to `Job Templates` and click on `New Job Templates`.

![Screenshot 2023-07-19 192335](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/c872c26f-5bd4-4d50-bc81-f6182df1fdfb)&nbsp;

**Step 3:-** Enter the `template name` and `template description`. Click on `Save`.

![Screenshot 2023-07-19 192754](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/bb00ddf3-730f-4af1-af2d-a109ef8fe0f7)&nbsp;
 
**Step 4:-** Once template is created, click on `Edit` button. By this way, you can able to add/configure new steps in a job template.

![Screenshot 2023-07-19 193120](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/d1eb9a69-64c0-4848-a949-bd65c5d602ca)&nbsp;

**Step 5:-** Click on `Add new step`.

![Screenshot 2023-07-19 200950](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/300364b0-a728-44f0-908d-c359417c1dc4)&nbsp;

**Step 6:-** Add the following steps in your job template.

![Screenshot 2023-07-20 175924](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/b9d89a25-10ab-46ad-9f40-4dfa843c3791)

**Step 7:-** You can add the custom values for any of your selected steps. You can follow the example below for slack notification.

![Screenshot 2023-07-19 203910](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/65bb2cb7-d9fa-4bea-9db6-682f323dd350)&nbsp;

## Follow the steps below for onboarding the application.

**Step 1:-** Click on Service Overview in your `<teamname>-application` and Click on Add Service.

![Screenshot 2023-06-23 014714](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/d23be7f9-a85b-48dc-aec5-af4f9d99a3fc)&nbsp;

**Step 2:-** Enter your service name and then click on `Save & Continue`.

- Follow this naming convention `<yourteamname-microservicename>`

![Screenshot 2023-06-23 001348](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/3d47e234-c418-4255-937b-d55473d57945)&nbsp;

**Step 3:-** Select the following details below.

- Environment: dev

- User Access Role Groups: `DEV` and `DEVOPS`

- Select Job Template: <yourtemplatename>

![Screenshot 2023-06-23 001705](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/cf532688-5739-4a00-b1fe-ba9d686d2832)&nbsp;

Step 4: Click on `Save and Continue`.

## **Build**

- Now, click on Configure Build.

![Screenshot 2023-06-23 001821](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/b508aed8-5ca5-4401-b7a9-7331777c39d2)&nbsp;

- Select the ci-cd-flutter: git@github.com:sandy724/ci-cd-flutter.git and click on Load Branches.

- Select the following details below:

  - Select Branch: Master

  - Build Context: `.`

  - Enter Docker File Path: `Dockerfile` and then click on Continue.

![Screenshot 2023-06-23 054343](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/2e49afb0-fc4e-4e93-bad5-94f209c92c5d)&nbsp;

  - Select the Language: Java and then click on Continue.

![Screenshot 2023-06-23 054523](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/fd1770a3-2525-4356-833f-4d1448a62b93)&nbsp;

- Skip and click on Continue.

![Screenshot 2023-06-23 003224](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/2adf4e53-8bba-437a-bc25-6be478b75a29)&nbsp;

- Click on Submit.

![Screenshot 2023-06-23 003256](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/62a47fbb-e8cd-4d6e-9b7b-0da61e3256a5)&nbsp;

- Click on Build Button and then Trigger Build.

![image](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/f86fb02a-7d67-4eb9-9cbb-750451138cb4)&nbsp;

- Scroll down and click on `Build#{BuildNumber}`, if you want to see the status and logs of the Build Image.

![Screenshot 2023-06-23 040640](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/a2d39346-a755-4e15-8d7e-7207cad91d6c)&nbsp;

## Stay Tuned!!! follow lab 2 for more updates.....
