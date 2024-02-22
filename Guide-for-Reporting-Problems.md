If you were referred to this page then it's possible we don't have enough information to troubleshoot your ticket.  Or perhaps, your researching what you need to do to open a support issue in advance.  Either way, we hope you find the following a helpful guide.

## General
Keep in mind the following when reporting problems.

**G1, Reported issues should be relevant to JVMXRay.** I say _should_ because we want everyone to be functional on JVMXRay that desires to use or try it.  However, our primary concern is making JVMXRay better so we may prioritize JVMXRay over related concerns.

**G2, Network topology.** Agent IP/Hostname and server IP/Hostname.  Relevant proxy and firewall information, if used. Console screen shots of ping, etc.

**G3, Logs.**  Relevant info like, type of logging framework, versions (copies of your maven includes).

**G4, Description of problem** Describe your problem or concern.  Any courses of action you choose to remedy?  Results of those actions, etc.  Anything you feel may be relevant.  Also please include a relevant tag for the issue.

```
*********************************************************************************************************
Redact all sensitive information. Never include any sensitive information in posts such as customer PII, 
social security numbers, names, etc.  We can't say what is or may be sensitive to you.  If you want 
to keep a secret, secret, don't share it with us or others on our forums.  Any information posted may be
shared by use or others.
*********************************************************************************************************
```

## Agent
When reporting problems with agent please include the following.

**A1, Operating system.**  On *NIX variants and OSX type, ```uname -a``` and copy/paste the output into your open issue. 

**A2, Requirements** Include the version information for software identified in the [Requirements](https://github.com/spoofzu/jvmxray/wiki/Requirements). 

**A3, JVMXRay Build.** What version/build of JVMXRay are you using?  We need to know the version of the repo you cloned.  Assuming you just cloned the repo, right click on the branch and copy/past the link into the issue for the JVMXRay build information.  This will help us match software on your system with code in the repository.

![mainpage](https://user-images.githubusercontent.com/8450615/107592003-b933ba80-6bc0-11eb-816b-d08e64fad729.png)

**A4, App configuration** What is the tech stack for your web application server?  Are you using Spring Framework, Apache, etc. Include any relevant version information, settings, etc.

