## Apk Publishing
Now we have generated the apk file lets publish that in our workspace

**Prerequisites for this Lab:-**

- Successful completion of lab 6.

**Step 1:-** Go to Your Job Template and Click on Edit Icon and Click on Add Step

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/849e70a9-042c-4839-b927-c4e07f1cb99b)

**Step 2:-** Search for Workspace_Publisher Add the Workspace_Publisher steps in our job template.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/e81015dc-2f88-412f-b3c5-443c8d2f6161)

**Step 3:-** Let's configure the Workspace_Publisher Step and to do so add the following instructions and click on Save.
```
FOLDER_TO_BE_COPIED=build/app/outputs/flutter-apk/app-release.apk
```
![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/ce69b2da-148c-4d7a-a1d1-1aa893c2d00c)

**Lets run the Job..**

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/50a3edcc-9ebe-4a7d-94e7-cc30e6b9bfab)

** Lets see the published Artifact Go to service overview and click on workspace.**

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/2d00ebc2-2a0e-4a45-84a8-120d56b88986)

**Here you can see the Published apk Congratulations....**

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/f3b00bd4-b95a-4067-96ff-9499135e0884)



