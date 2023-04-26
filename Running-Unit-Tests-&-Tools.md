# Unit Tests at Build Time
When you build the source on the CLI if the project builds correctly you will see the following,
```
[INFO] Tests run: 27, Failures: 0, Errors: 0, Skipped: 0, Time elapsed: 0.631 s - in org.jvmxray.test.bin.AgentAPITest
```
This tells you the test completed successfully.  The unit test is really basic but it's helpful to identify coding issues that cause compile problems.  Next you will notice a typical Maven summary.
```
...
[INFO] ------------------------------------------------------------------------
[INFO] Reactor Summary for jvmxray 0.0.1:
[INFO] 
[INFO] jvmxray ............................................ SUCCESS [  0.157 s]
[INFO] jvmxray-agent ...................................... SUCCESS [  2.698 s]
[INFO] jvmxray-demo ....................................... SUCCESS [  0.260 s]
[INFO] integration-tests .................................. SUCCESS [  1.595 s]
[INFO] ------------------------------------------------------------------------
...
```
The build log also provides some sample output from JVMXRay to give you an idea of the type of information that will come out of your server.

```
...
2023.04.13 at 15:57:49 CDT | socketmulticast | {version=0.1} |  WARN | SOCKET_MULTICAST | 6d1d8b38cf8192e8-3fe124b8-1877c690103-8000 | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test | miltons-mbp.lan | 192.168.40.181 | 
2023.04.13 at 15:57:49 CDT | socketmulticastwithttl | {version=0.1} |  WARN | SOCKET_MULTICAST_WITH_TTL | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7fff | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test | miltons-mbp.lan | 192.168.40.181 | 5
2023.04.13 at 15:57:49 CDT | propertiesany | {version=0.1} |  WARN | PROPERTIES_ANY | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7ffe | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test |  |  | 
2023.04.13 at 15:57:49 CDT | accessthread | {version=0.1} |  WARN | ACCESS_THREAD | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7ffd | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test | main |  | 
2023.04.13 at 15:57:49 CDT | accessthreadgroup | {version=0.1} |  WARN | ACCESS_THREADGROUP | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7ffc | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test | main |  | 
2023.04.13 at 15:57:49 CDT | factory | {version=0.1} |  WARN | FACTORY | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7ffb | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test |  |  | 
2023.04.13 at 15:57:49 CDT | classloadercreate | {version=0.1} |  WARN | CLASSLOADER_CREATE | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7ffa | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test |  |  | 
...
2023.04.13 at 15:57:49 CDT | packageaccess | {version=0.1} |  WARN | PACKAGE_ACCESS | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7fea | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test | dummypackageaccess.jar |  | 
2023.04.13 at 15:57:49 CDT | socketconnect | {version=0.1} |  WARN | SOCKET_CONNECT | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7fe9 | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test | localhost | 8081 | 
2023.04.13 at 15:57:49 CDT | socketconnectwithcontext | {version=0.1} |  WARN | SOCKET_CONNECT_WITH_CONTEXT | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7fe8 | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test | localhost | 8081 | java.security.AccessControlContext@66196913
2023.04.13 at 15:57:49 CDT | accesssecurity | {version=0.1} |  WARN | ACCESS_SECURITY | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7fe7 | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test | securityaccesstarget |  | 
2023.04.13 at 15:57:49 CDT | packagedefine | {version=0.1} |  WARN | PACKAGE_DEFINE | 6d1d8b38cf8192e8-3fe124b8-1877c690103-7fe6 | 045db2423ef7485e-40573590-18725e16a5e-8000 | unit-test | dummypackagedefinition.jar |  | 
...
```

# Generating Sample JVMXRay Logs Offline
If you want to experiment with JVMXRay outside your server you can generate some log data immedately using [GenRandomBigData](https://github.com/spoofzu/jvmxray/blob/master/integration-tests/src/test/java/org/jvmxray/test/bin/GenRandomBigData.java).  GenRandomBigData works by calling various SecurityManager methods at random.  Adjust the static constant, recompile, and run to adjust the number of events created to meet your needs.  The test as is generates a JVMXRay log with 100k sample events.  If your business processes logs these sample events can be helpful to experiment and tune JVMXRay to meet your needs.

> private static final int RECORDS_MAX = 100000;

Keep in mind the machine readable logs look a little different from the unit test logs.  Following is an example of CSV logs under logback.

```
timestamp,thread,mdc,logger,level,message
2023-04-21T17:46:26.921Z,main,version=0.1,org.jvmxray.agent.driver.jvmxraysecuritymanager.events.accessthread, WARN,EVENTTP={ACCESS_THREAD} EVENTID={1419ec2b0cd64d8b-6fed6744-187a4ecace8-8000} AID={045db2423ef7485e-40573590-18725e16a5e-8000} CATEGORY={unit-test} P1={main} P2={} P3={}
2023-04-21T17:46:26.923Z,main,version=0.1,org.jvmxray.agent.driver.jvmxraysecuritymanager.events.exit, WARN,EVENTTP={EXIT} EVENTID={1419ec2b0cd64d8b-6fed6744-187a4ecace8-7fff} AID={045db2423ef7485e-40573590-18725e16a5e-8000} CATEGORY={unit-test} P1={28} P2={} P3={}
...
```

# Run JVMXRay Demo Web Application from Intellij
A demo web application is included for generated some security events for JVMXRay to capture.  To set this up you will need Tomcat installed.  In the Intellij Run/Debug Configurations select your Application Server in the drop-down selection.  Next, type in the URL the demo server, select the web server ports so you don't conflict with other apps in your development environment.  Following is a sample screen shot of the configuration.
![demo-web-app-config](https://user-images.githubusercontent.com/8450615/234332619-92d2657d-b36b-436a-bd8f-73b74fc584bf.jpg)

# Using the Injector
The injector is a tool run via the command line to insert the JVMXRay payload into the target process.  Normally, this is a Java Agent which loads the JVMXRay security manager.  The security manager externalizes the application security events as log messages by logging them using SLF4J, a lightweight logging facade.  SLF4J supports various logging platforms like, log4j2, logback, Java Util Logginging, etc.  You can also use the various appenders made for these platforms.  Prior to running JVMXRay you will need to understand confirmation of the target, normally your web server.  For instance, if your server already uses a framework like logback, then you have the logback libraries in your deployment and in your classpath.  In this case, you'll will need to improve the JVMXRay agent dependencies and remove all the dependencies from the JVMXRay agent except the SLF4J libraries.  Logging can be configured many ways, there's book available on logback, SLF4J, describing optimal configuration.  Following is a quick overview on configuring the injector.

```
# If JVMXRay dependencies in the classpath...
java org.jvmxray.agent.driver.jvmxrayinjector -pid=12345 --agentbasepath=/Users/milton/jvmxray-agent/ --agentpayload=/Users/milton/github/jvmxray/jvmxray-agent/target/jvmxray-agent-0.0.1-jar-with-dependencies.jar

# Open up the debug UI to manually inject (for experimenting/debugging)
java org.jvmxray.agent.driver.jvmxrayinjector --debugui --agentbasepath=/Users/milton/jvmxray-agent/ --agentpayload=/Users/milton/github/jvmxray/jvmxray-agent/target/jvmxray-agent-0.0.1-jar-with-dependencies.jar
```

Following is an image of the Injector Debug you can use for manual debug sessions.  Normally, you will be running the injector headlessly from the CLI as a script.  Still the GUI is helpful for debug sessions or when developing in the IDE.
![jvmxray-debugui](https://user-images.githubusercontent.com/8450615/234333394-8b4a3166-5409-4480-852d-202de065aab3.jpg)

This is an example of the IntelliJ configuration to run the Injector Debug.  
![jvmxray-injector-config](https://user-images.githubusercontent.com/8450615/234334793-d148706f-d17f-4e37-809a-cdee12aa234f.jpg)

Shown here are my CLI argument which are not shown in the previous image.
```
--debugui
--agentbasepath=/Users/milton/jvmxray-agent/
--agentpayload=/Users/milton/github/jvmxray/jvmxray-agent/target/jvmxray-agent-0.0.1-jar-with-dependencies.jar
```

**Special notes on JVMXRay dependencies**
The dependencies you decide to include in the target payload to inject depend upon your requirements and the target your monitoring. What does that mean?  If your server is already logging with a framework like logback or log4j2 your then those dependencies are already in your server's classpath.  You can reduce the dependencies you include the in the jvmxray-agent-0.0.1-jar-with-dependencies.jar to the SLF4J APIs only.  In this case, JVMXRay will log using your servers target logging platform and log configuration.  Don't forget to the update your servers log configuration to handle the JVMXRay namespaces and handle security events according to your requirements.  To get some ideas see the following, [logback.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/src/main/resources/logback.xml).

**For more on the Injector**
See [General Web Server Configuration](https://github.com/spoofzu/jvmxray/wiki/General-Web-Server-Configurations)
