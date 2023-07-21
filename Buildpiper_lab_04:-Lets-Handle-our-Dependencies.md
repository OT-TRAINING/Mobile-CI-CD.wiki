In our Previous Lab we have secured our codebase Now in this lab lets Handle our Dependencies...

Prerequisites for this Lab:-

- Successful completion of lab 3.

**What do we mean by Dependencies?**

A software dependency is a relationship between software components where one component relies on the other to work properly. For example, if a software application uses a library to query a database, the application depends on that library.

## Dependencies
Let's Begin

We have a Step created in our Ecosystem which will Gather and install all the required Dependencies of our code accordingly, so lets add that step in our Job Template and see things into actions...

**Step 1:-** Go to Your Job Template and Click on Edit Icon and Click on Add Step

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/038cc152-a4c1-47f8-ab40-c84191241fd8)

**Step 2:-** Search for flutter step Add the flutter step steps in our job template.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/b333afb7-0df5-47e8-8856-cf3684ac38b8)

**Step 3:-** Let's configure the flutter step and to do so just select **pub get** from the drop down and click on Save.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/e903a40f-ebb3-4acc-8e6f-7dad0d2c10e5)

**Step 4:-** Now your Job template should look like this.

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/d8ecf8ff-2396-474f-9325-25db266dd9bd)

**Perfect Lets Run Our Job and see things in action what say...**

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/203ae341-b9e0-4aa5-93ab-1cd2b0395ebc)

Hurraaayyy All dependencies are now Installed...


