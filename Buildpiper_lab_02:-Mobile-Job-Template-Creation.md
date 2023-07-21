
In this lab, we will create Job Template for our Mobile Application.

Prerequisites

- Teamname-Application

- Service Onboarded

## Before proceeding further, let's understand what Job Template is?<br />

Job Template (also known as powerhouse of Buildpiper) is a set of logical operations which we define to perform the CI/CD.

In this section we will create the job template. 

**Step 1:-** Click on your teamname application then go to `Job Templates` and click on `New Job Templates`.

![Screenshot 2023-07-19 192335](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/c872c26f-5bd4-4d50-bc81-f6182df1fdfb)&nbsp;

**Step 2:-** Enter the `template name` and `template description`. Click on `Save`.

![Screenshot 2023-07-19 192754](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/bb00ddf3-730f-4af1-af2d-a109ef8fe0f7)&nbsp;
 
**Step 3:-** Once template is created, click on `Edit` button. By this way, you can able to add/configure new steps in a job template.

![Screenshot 2023-07-19 193120](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/d1eb9a69-64c0-4848-a949-bd65c5d602ca)&nbsp;

**Step 5:-** Whenever we create a new Job Template it comes with default set of steps as you can see it below. For this application, we need to remove certain steps.

- pre hook

- build_image 

- push_image

- post hook<br />

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/c93a78c9-c912-422a-9ca7-46eaa7473d3b)&nbsp;

## Cloning
After removing the Jobs. Your template would look like this.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/cfd18c4f-6827-40cf-bc33-4338f8841e2c)&nbsp;

**Step 6:-** Go to your `team-application` and click on `Edit`.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/73b729a5-517d-4452-af44-1415095c4a2d)&nbsp;

**Step 7:-** Select `<your-new-template>` template from the dropdown and Click on `Save & Continue`.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/dcbb035d-f92c-4651-85e5-63c31fa2f6de)&nbsp;

**Step 8:-** You can validate your updated job template. You can click on `Build` and then `Trigger Build`.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/115d2978-0ee3-487b-a105-48c7fa8c05ae)&nbsp;

**Step 9:-** Scroll down and click on Build#{BuildNumber} to check the status and logs of the Build Image.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/7132ae6a-298b-44d2-9ce6-0b86dd5cc466)&nbsp; 

**Step 10:-** As we can see that our cloning Job completed successfully.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/9878225b-3e51-488a-9c74-dfaa0ab4c34b)&nbsp;

## Hurrayy!!! Successfully Test Job Triggered.....