## Let's Begin

In this lab, we will be installing all the dependencies which are required for building our Mobile Application.

Prerequisites

- Team-Application

## Before proceeding further, let's understand what Job Template is?<br />

Job Template (also known as Powerhouse of Buildpiper) is a set of logical operations which we define to perform the CI/CD.


In this section we will create the job template. 

**Step 1:-** Use provided Buildpiper credentials to `Sign In`.

![Screenshot 2023-07-19 191106](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/a5291baf-725c-40dd-9828-f7f4c9b3d542)&nbsp;

**Step 2:-** Click on your teamname application then go to `Job Templates` and click on `New Job Templates`.

![Screenshot 2023-07-19 192335](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/c872c26f-5bd4-4d50-bc81-f6182df1fdfb)&nbsp;

**Step 3:-** Enter the `template name` and `template description`. Click on `Save`.

![Screenshot 2023-07-19 192754](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/bb00ddf3-730f-4af1-af2d-a109ef8fe0f7)&nbsp;
 
**Step 4:-** Once template is created, click on `Edit` button. By this way, you can able to add/configure new steps in a job template.

![Screenshot 2023-07-19 193120](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/d1eb9a69-64c0-4848-a949-bd65c5d602ca)&nbsp;

**Step 5:-** Whenever we create a new Job Template it comes with default set of steps as you can see it below. For this application, we need to remove certain steps.

- build_image 

- push_image<br />

![Screenshot 2023-07-21 201644](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/7abeb560-9488-4888-a6e8-7943f7b4fe60)&nbsp;

**Step 6:-** Click on `Add new step`.

![Screenshot 2023-07-21 202313](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/c59a102b-01de-412e-a0ff-6ec8f0ea3047)&nbsp;

**Step 7:-** Add the following steps in your job template.

## Gitleaks 

We are using it for scanning the entire Git history of a repository to find instances where sensitive information, such as passwords, API keys, access tokens, and other confidential data, might have been unintentionally committed. 

![Screenshot 2023-07-21 203219](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/f8f0d5d8-763f-4c51-b691-f1cd64ef3796)&nbsp;

For configuring it, add the following instructions and click on `Save`.

```
WORKSPACE: /bp/workspace<br />
FORMAT_ARG: json<br />
OUTPUT_ARG: gitleaks.json<br />
SLEEP_DURATION: 5s<br />
```

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/47456364-e17c-48c8-8f11-76108c4565cc)&nbsp;

Similarly, we need to add the below steps as well.<br />

## flutter step

We are using it for installing the required dependencies for apk package. For configuration, select the `pub get` from the drop-down and click on `Save`.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/e8d604a2-99c8-468a-987e-9582eeaf9dd4)&nbsp;

Click on Save and follow the below image for rearranging the steps.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/dfac97f5-442f-4887-841e-12bc1f2350fa)&nbsp;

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

![Screenshot 2023-07-21 120521](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/be22a923-e30e-4e1a-944f-a78a41adcd0e)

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

![Screenshot 2023-06-23 003631](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/12c2f2b3-302f-47b8-911b-d27bc23be407)&nbsp;

- Scroll down and click on `Build#{BuildNumber}`, if you want to see the status and logs of the Build Image.

![Screenshot 2023-06-23 004059](https://github.com/OT-TRAINING/BuildWithBuildPiper-2/assets/13820265/68c89466-e03b-478c-99b7-171624024296)&nbsp;

## Stay Tuned!!! follow lab 2 for more updates.....
