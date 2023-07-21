
As test cases have been passed, we are ready to build our Apk.

Prerequisites

- Team-Application

- Job Template

- Setup Service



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
