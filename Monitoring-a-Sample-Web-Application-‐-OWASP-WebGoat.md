The best way to experience what JVMXRay can do from a monitoring perspective is monitoring OWASP WebGoat.  OWASP WebGoat is a purposefully insecure web application.  It's designed to provide a platform for security learning while not causing any trouble.  To get monitoring running and see some sample data do the following.

1) **Navigate to local github projects folder**.  If you don't have one, the you can create one.  I suggest creating a folder 'github' off your user home directory.  For me on the Mac my user home is, '/Users/milton'.  Create the 'github' folder if needed and CD into it.

3) **Build JVMXray from source**. See the [Download & Create Binaries From Source](https://github.com/spoofzu/jvmxray/wiki/Download-&-Create-Binaries-From-Source)

3) **Build WebGoat from source**. Navigate to the OWASP WebGoat GitHub site, extract a copy of the repro, and built it from source.  See [OWASP WebGoat GitHub site](https://github.com/WebGoat/WebGoat) for details.  It's a similar process as JVMXRay.

4) **Run WebGoat with JVMXRay Agent installed**. In the jvmxray source root you will find a 'scripts' folder.  Within the scripts folder you will notice a wgtest.sh script.  Open the script file with your favorite editor.  Edit the GIT_DIR variable to your git repo root, were JVMXRay and WebGoat cloned repo's reside.  Make sure permissions on the wgtest.sh are appropriate and wgtest.sh is set to runnable.  
```
#!/bin/bash

# Script to run WebGoat with a JVMXRay Agent
# Author: Milton Smith
# Date: April 24, 2025
# Purpose: Configures and runs WebGoat with the JVMXRay Agent.  If your running Xray in other
#   scenarios and sending logs to other places, like your centralized log server, you will
#   need to make improvements to meet your requirements.
#
# Base configuration variables
#
# Base folder where GIT is installed.  Xray and WebGoat clonned repos should be here, if your testing.
GIT_DIR="/Users/milton/tmp"
#
# Base folder for Xray's log output, xray configs, etc.
JVMXRAY_BASE="${GIT_DIR}/jvmxraybase"
#
# WebGoat cloned repo, if your testing
WEBGOAT_DIR="${GIT_DIR}/WebGoat"
#
# Xray logs.  We use it to store WebGoat console log in same folder.
LOG_DIR="${JVMXRAY_BASE}/jvmxray/logs"
...
```

Run it like so, sh wgtest.sh.  WebGoat should start.  In your GIT_DIR, your git root, you should see a new folder created, 'jvmxraybase'.  The jvmxraybase contains various folders and settings you can explore.  As you click around in WebGoat, open lessons, you should notice HTTP requests, file operations, another security events logged.

Enjoy exploring security JMVMXRay with WebGoat!


**Mission Accomplished, Your Running JVMXRay!**