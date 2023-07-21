## Gitleaks
Now we have our code base cloned in our working environment lets ensure that our repository should not have any sensitive information, such as passwords, API keys, access tokens, and other confidential data.

Prerequisites for this Lab:- 

- Successful completion of lab 1 and 2.

**What is Gitleaks ?**

Gitleaks is an open-source SAST (static application security testing) command line tool for detecting and preventing hardcoded secrets like passwords, API keys and tokens in Git repositories.

**Step 1:-** Go to Your Job Template and Click on Edit Icon and Click on **Add Step**

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/d9b3196e-81e4-4c71-9025-f9300bf94b11)


**Step 2:-** Search for Gitleaks Add the Gitleaks steps in our job template.

![Screenshot 2023-07-21 203219](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/f8f0d5d8-763f-4c51-b691-f1cd64ef3796)&nbsp;

**Step 3:-** Let's configure the Gitleaks Step and to do so add the following instructions and click on `Save`.

```
WORKSPACE: /bp/workspace
FORMAT_ARG: json
OUTPUT_ARG: gitleaks.json
SLEEP_DURATION: 5s
```

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/138808639/47456364-e17c-48c8-8f11-76108c4565cc)&nbsp;

**Perfect Lets Run Our Job and see what happens..**

![image](https://github.com/OT-TRAINING/Mobile-CI-CD/assets/133739587/5ab7bc9c-c780-433e-9804-7cee71702010)

**No Imposter Found Hurraayyy!!!!!**

