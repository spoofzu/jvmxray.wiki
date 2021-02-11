**path=/integration-tests/src/test/java/org/owasp/jvmxray/NullSecurityManagerTest.java**
**class=org.owasp.jvmxray.NullSecurityManagerTest**
junit test to ensure build compiles and each method implemented by java.lang.SecurityManager produces a successful expected result when called.  Not a comprehensive test by any measure but basic quality assurance.  The test is run via junit in the usual ways.  The test setup begins by setting debug logging on in the agent, creating an instance of NullSecurityManager, which extends SecurityManager, and calling each of it's methods.  If the test server is running (e.g., JVMXRayStandaloneServer) the events are sent to the server.  If the agent db is configured, a SQLite* DB will be created on the agent, useful for testing.  Finally, if both the server and DB are unable on the agent, the events are sent to the console.  Once the test is started it will run until it's conclusion and terminate.  This unit test runs each time the project is built, although it runs without the server by default.

**path=/jvmxray-collector/src/test/java/org/owasp/jvmxray/JVMXRayStandaloneServer.java**
**class=org.owasp.jvmxray.JVMXRayStandaloneServer.java**
A lightweight http web application service has been developed that implements the projects requirements.  JVMXRayStandaloneServer includes a main() and is started from Java in the usual ways (e.g., IDE, or command line, etc).  If started from your IDE via right clicking on the file then it's possible to debug both the agent and server in the same IDE session and handy for development.  Once the server is started it runs until it's terminated.

![intelij](https://user-images.githubusercontent.com/8450615/107569644-6a285e00-6b9d-11eb-8c5b-c97c6531e0e6.png)

**From a web browser, navigate to http://localhost:9123/api/config/**
When the server is running, navigating to this page will trigger the jvmxrayclient.properties file to be sent to the browser window.  This is the configuration file that will initialize the agent with the desired properties.  If the end-point is unavailable for any reason it's loaded locally from the agent's classpath.  The test is useful to see what the server is sending to the agent for configuration.  This end-point is available if JVMXRayStandaloneSever is running and firewalls are not blocking your connection between your browser and the server.

![config](https://user-images.githubusercontent.com/8450615/107564736-a1940c00-6b97-11eb-8a3e-7b374c79792b.png)

**Config Note(s)**
* Feb 10, 2021, Today the configuration returned to agents is the same for all agents.  However, in the future it's expected to return different configuration depending upon the agents identity.
* All configuration variables are resolved on the client.  For example, ```jvmxray.event.nullsecuritymanager.directory=${sys:user.home}${sys:file.separator}``` is resolved after it's de-serialized on the agent.  This provides interesting management capabilities for wide deployments.

**From a web browser, navigate to http://locahost:9123/api/status/**
When the server is running, navigating to this page produces a minimal performance analysis.  For the moment, information about transaction performance is included but it may be expanded to be more useful in the future.  The performance information is interesting to understand the state of the server.  The tool is not intended as a replacement for commercial performance analysis tools but it's thought some basic support included by default will help everyone.  This end-point is available if JVMXRayStandaloneSever is running and firewalls are not blocking your connection between your browser and the server.

![jvmxrayperformance](https://user-images.githubusercontent.com/8450615/107563031-6e507d80-6b95-11eb-8428-4d8e29bb2da7.png)

**Enable logging on agent**
The agent requirements are such that slf4j compliant loggers are not supported on the agent.  To enable debug logging on the agent assign the following System property to enable logging,

```
System.setProperty("jvmxray.lightlogger","DEBUG");
```
OR
```
-Djvmxray.lightlogger=DEBUG
```

Different log levels are supported like, NONE, DEBUG, INFO.  NONE is the default and disables most logging.  DEBUG is useful for testing but not very practical for production use.  DEBUG includes all error messages and all INFO type messages.  INFO is only INFO messages and produces much less output than DEBUG.

**Enable logging on the server**
Server logging is configured via [logback.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-collector/logback.xml) configuration on the server.  For more information about logback, see the [Logback Project Documentation](https://logback.qos.ch/documentation.html) page.  A book is offered by the project team or books are also available on Amazon.