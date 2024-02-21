# Unit Tests at Build Time
When you build the source on the CLI if the project builds correctly you will see the following,
```
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.261 s -- in org.jvmxray.platform.agent.unitest.APIUnitTest
[INFO] Running org.jvmxray.platform.agent.unitest.XRPropertyBaseTest
[INFO] Tests run: 5, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.022 s -- in org.jvmxray.platform.agent.unitest.XRPropertyBaseTest
[INFO] 
[INFO] Results:
[INFO] 
[INFO] Tests run: 32, Failures: 0, Errors: 0, Skipped: 0
```
This tells you the unit tests completed successfully.  The unit test is basic but it's helpful to identify coding issues that cause compile problems.  Next you will notice a typical Maven summary.
```
...
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary for jvmxray 0.0.1:
[INFO] 
[INFO] jvmxray ............................................ SUCCESS [  0.134 s]
[INFO] shared ............................................. SUCCESS [  2.876 s]
[INFO] agent .............................................. SUCCESS [  5.686 s]
[INFO] logserver .......................................... SUCCESS [  0.153 s]
[INFO] ------------------------------------------------------------------------
...
```
The Maven build output provides some sample output from the JVMXRay unit tests to give you an idea of the type of information that will come out of your server.

```
...
[INFO] -------------------------------------------------------
[INFO]  T E S T S
[INFO] -------------------------------------------------------
[INFO] Running org.jvmxray.platform.agent.unitest.APIUnitTest
2024.02.21 at 14:49:02 CST | main | org.jvmxray.events.socket.multicast | DEBUG | AID=c2f97677bbccd0c2-6347816e-18d9eb374b8-8000 EID=d30519e0632c1231-2efb2d2c-18dcd6dd19d-8000 CAT=unit-test P1=miltons-mbp.lan P2=192.168.40.180 P3= CL=app:jdk.internal.loader.ClassLoaders$AppClassLoader
2024.02.21 at 14:49:02 CST | main | org.jvmxray.events.socket.multicastwithttl | DEBUG | AID=c2f97677bbccd0c2-6347816e-18d9eb374b8-8000 EID=d30519e0632c1231-2efb2d2c-18dcd6dd19d-7fff CAT=unit-test P1=miltons-mbp.lan P2=192.168.40.180 P3=5 CL=app:jdk.internal.loader.ClassLoaders$AppClassLoader
2024.02.21 at 14:49:02 CST | main | org.jvmxray.events.system.propertiesany | DEBUG | AID=c2f97677bbccd0c2-6347816e-18d9eb374b8-8000 EID=d30519e0632c1231-2efb2d2c-18dcd6dd19d-7ffe CAT=unit-test P1= P2= P3= CL=app:jdk.internal.loader.ClassLoaders$AppClassLoader
2024.02.21 at 14:49:02 CST | main | org.jvmxray.events.access.thread | DEBUG | AID=c2f97677bbccd0c2-6347816e-18d9eb374b8-8000 EID=d30519e0632c1231-2efb2d2c-18dcd6dd19d-7ffd CAT=unit-test P1=main P2= P3= CL=app:jdk.internal.loader.ClassLoaders$AppClassLoader
...
```
# Visualizing log output
Keep in mind JVMXRay uses logback logging framework for handing security events.  Logback is highly configurable so the same log information previously shown is only one of the many possiblities.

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
