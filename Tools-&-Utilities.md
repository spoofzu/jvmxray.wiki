# Using the Injector (optional)
The Injector tool is provided for development purposes.  It's generally not required for monitoring.  JVMXRay Agent is typically loaded via Java command line options on the server (e.g., -javaagent).  The injector is run via the command line to insert the JVMXRay agent(jar) into a running target process like a Java web application server you wish to monitor.  Once deployed, the agent attaches to the target process and facilitates security event logging/monitoring. The injector may be run in two modes, 1) headless, for integration with shell scripts, 2) headfull, providing a simpler users interface. Following is a quick overview on configuring the injector.

```
# Running Injector headless.
java org.jvmxray.agent.driver.jvmxrayinjector -pid=12345 --agentbasepath=/Users/milton/ --agentpayload=/Users/milton/github/jvmxray/agent/target/agent-0.0.1.jar

# Running Injector headful (with User Interface)
java org.jvmxray.agent.driver.jvmxrayinjector --debugui --agentbasepath=/Users/milton/ --agentpayload=/Users/milton/github/jvmxray/agent/target/agent-0.0.1.jar
```

Following is an image when running the headful Injector Debug.
![jvmxray-debugui](https://user-images.githubusercontent.com/8450615/234333394-8b4a3166-5409-4480-852d-202de065aab3.jpg)

Following is an example of the IntelliJ configuration to run the headful Injector Debug.  
![jvmxray-injector-config](https://user-images.githubusercontent.com/8450615/234334793-d148706f-d17f-4e37-809a-cdee12aa234f.jpg)

Shown here are my CLI argument which are not shown in the previous image.
```
--debugui
--agentbasepath=/Users/milton/
--agentpayload=/Users/milton/github/jvmxray/agent/target/agent-0.0.1.jar
```

**For more on the Injector**
See [General Web Server Configuration](https://github.com/spoofzu/jvmxray/wiki/General-Web-Server-Configurations)