
Following are general instructions to run JVMXRay under any Java application or Java application server.

1) **Determine your project logging requirements and goals.** JVMXRay monitors apps by injecting code into a target running process, usually a running web server.  This means it's likely your web app has already selected the logging framework and initialized it. For JVMXRay's purposes you need to decide, 1) do you want JVMXRay's events to be included in your web application logs, 2) or should JVMXRay's logs be distinct.  I prefer separate logs but you may desire to integrate the JVMXRay event logs into your existing centralized logging solution. 

2) **Determine agent dependencies based on requirements.** If JVMXRay is logging to the existing server then it's likely you need only the SLF4J binaries.  Alternatively, if you need log4j2 support projects dependencies jar includes both SLF4J and log4j2.  Regardless, JVMXRay is an SLF4J compliant event logging library.  For assistance in determining dependencies based on your requirements see the [SLF4J Manual](https://www.slf4j.org/manual.html).

3) **Update logging configs.** If you integrate JVMXRay into your applications logging you will need to update your logging configs accordingly.  Alternatively, if your logging your event traffic distinctly you may use a separate configuration.  The [SLF4J Manual](https://www.slf4j.org/manual.html) is helpful here as well.  If your running the demo the included configuration will work, resources/log4j2.xml.

4) **Obtain PID for target process.** You can do this a number of ways depending on your platform.  The injector tool jvmxrayinjector includes a parameter to pass the PID number or a PID file common on *NIX systems.  Normally, the jvmxrayinjector runs headless for server compatibility; however, for hands on IDE debug sessions there is a GUI mode you can use to identify processes, supported server types, etc.

5) **Use the injector and your target PID to deploy monitoring on your app** The injector provides various command line options.
```
java -classpath yourdeploymentjar.jar org.jvmxray.agent.driver.jvmxrayinjector --help
 -ab,--agentbasepath <PATH>      Base path used by the agent.
 -ap,--agentpayload <JAR FILE>   Path to the agent payload JAR file.
 -du,--debugui                   Open the debug UI.
 -f,--pidfile <PID FILE>         Path to the file containing the PID of
                                 the target process.
 -h,--help
 -i,--pid <PID VALUE>            PID of the target process.
```
Typical command line option combinations depending feature.

Passing PID number directly
```
java -classpath yourdeploymentjar.jar org.jvmxray.agent.driver.jvmxrayinjector --pid=1234 --agentbasepath=/Users/milton/jvmxray-agent/ --agentpayload=/Users/milton/github/jvmxray/jvmxray-agent/target/jvmxray-agent-0.0.1-jar-with-dependencies.jar
```

Passing PID indirectly via a PID file
```
java -classpath yourdeploymentjar.jar org.jvmxray.agent.driver.jvmxrayinjector --pidfile=/Users/milton/tomcat/apache-tomcat-10.0.6/bin/catalina.pid --agentbasepath=/Users/milton/jvmxray-agent/ --agentpayload=/Users/milton/github/jvmxray/jvmxray-agent/target/jvmxray-agent-0.0.1-jar-with-dependencies.jar
```

Running the debug GUI
```
java -classpath yourdeploymentjar.jar org.jvmxray.agent.driver.jvmxrayinjector --debugui --agentbasepath=/Users/milton/jvmxray-agent/ --agentpayload=/Users/milton/github/jvmxray/jvmxray-agent/target/jvmxray-agent-0.0.1-jar-with-dependencies.jar
```
The tool is designed to run in headless configuration for compatibility with scripted installs.  However, the tool also includes a desktop GUI interface for hands-on debug/configuration sessions.  The debug option enables the UI.  The tool shows injectable targets for testing sessions.  If your not using your web apps logging config make sure to include the one you plan to use in the injectors classpath as well.  

**Mission Accomplished, Your Running JVMXRay!**