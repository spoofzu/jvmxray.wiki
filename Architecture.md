
# Summary
JVMXRay is a technology useful for monitoring web application activities to protected resources.  Throughout the operational lifecycle of a running web application it uses many protected resources like, files, sockets, code packages, etc.  JVMXRay monitors these events and logs them as messages using popular logging frameworks.  When an event occurs, various metadata about the event is put into a log message and sent using logback. 

Most technical staff are familiar with these logging frameworks, managing logs, challenges like log centralization, etc.  Generally, anything your doing with your current log messages can likely be easily extended to JVMXRay events.

````
INFORMATION
The following diagram shows how JVMXRay fits into a web application
and how it integrates into existing logging technology.
````

![jvmxrayarchitecture](https://user-images.githubusercontent.com/8450615/230442589-40579b2a-977a-49f6-b84a-9fe764e087e6.jpg)

# Components
**Injector**, The injector deploys a code package (e.g., agent) into a target process based on, PID or PID file.

**JVMXRay agent**, Agent injected dynamically into a target process (by the injector). Sets up the code for monitoring.

**JVMXRay deployment package**, Code package for monitoring a Java applications access to protected resources. The target can be any JVM but most often a web server.  The build generates two deployment packages, one without dependencies and one with dependencies.  The agents [pom.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/pom.xml) includes dependencies for SLF4J using log4j2.  However, the dependencies for logback are commented out in the pom.  If you need logback, comment out log4j, and uncomment logback.  Easy breezy.  

**logback.xml**, JVMXRay logging is configuring using logbacks configuration. 

**../agent/agent.properties**, provides end-user configurable unique server identity and category identifier.  Following is a sample file.
>   #JVMXRay Unique Agent Identity<br/>
>   #Mon Mar 27 20:42:22 CDT 2023<br/>
>   cat=unit-test<br/>
>   aid=045db2423ef7485e-40573590-18725e16a5e-8000<br/>

# Project Modular Organization

**agent**, JVMXRay Agent code.  This is code deployed in the target server.

**logserver**, The JVXRay log server is used to collect security events from disparate servers in a cloud environment.  As events from remote sources arrive, they can be processed by logback in many ways.  Saving security events to files, as HTML pages, databases, no-SQL DBs, and more.

**script**, Convenience scripts.

**shared**, Shared supporting code for JVMXRay.

# Important Files

**agent-0.0.1-agent-w-deps.jar**, JVMXRay deployment package(agent&logserver).

# Logging Namespace Assignments

SLF4J frameworks log messages using loggers that are associated with hierarchical namespaces.  The namespaces are useful means to control what is logged and the disposition or handing of the message traffic.  JVMXRay makes use of the following namespace conventions when logging events.  These are important for configuring logback to select the JVMXRay events of interest for your project.
```
**org.jvmxray.events.access.target**, access to a target. 
**org.jvmxray.events.access.thread**, access to a thread.
**org.jvmxray.events.access.threadgroup** access to a threadgroup.

**org.jvmxray.events.io.filedelete**, named file deleted. 
**org.jvmxray.events.io.fileread**, named file read. 
**org.jvmxray.events.io.filereadwithcontext**, file read, additional context. 
**org.jvmxray.events.io.filereadwithfiledescriptor**, file with descriptor read. 
**org.jvmxray.events.io.filewrite**, file written.
**org.jvmxray.events.io.filewritewithfiledescriptor**, file written with descriptor.

**org.jvmxray.events.classloader.create**, classloader was created.
**org.jvmxray.events.classloader.packageaccess**, classloader accessed package.
**org.jvmxray.events.classloader.packagedefine**, classloader defined.
**org.jvmxray.events.classloader.load.class**, classloader loaded named class.
**org.jvmxray.events.classloader.load.resource**, classloader loaded named resource.

**org.jvmxray.events.permission.check**, permission checked.
**org.jvmxray.events.permission.checkwithcontext**, permissioned checked with context.

**org.jvmxray.events.system.exit**, Target application exiting.  (e.g., System.exit()).
**org.jvmxray.events.system.execute**, Process executed (e.g., Runtime.exec()).
**org.jvmxray.events.system.link**, Dynamic linking.
**org.jvmxray.events.system.print**, Printer job.
**org.jvmxray.events.system.propertiesany**, Property accessed.
**org.jvmxray.events.system.properertiesnamed**, Named property accessed.
**org.jvmxray.events.system.factory**, Socket factory assigned.

**org.jvmxray.events.socket.accept**, Accept socket connection from host and port.
**org.jvmxray.events.socket.connect**, Open connection to specified host and port.
**org.jvmxray.events.socket.connectwithcontext**, Open connection to specified host with additional context.
**org.jvmxray.events.socket.listen**, Listen for incoming connections on port.
**org.jvmxray.events.socket.multicast**, Broadcast traffic.  Seldom used.
**org.jvmxray.events.socket.multicastwithttl**, Broadcast traffic.  Seldom used.
```

# Event Content and Filtering

Armed with an understanding of the namespace assignments it's possible to avoid logging events outside of requirements as well as handle some types of events differently than others. Like most logging systems, logging at low levels like _debug_ produces more detailed event information in logs and than web logging at _error_ for example.  This is also true when logging events with JVMXRay.

**DEBUG**, **INFO**, When logging events at INFO and DEBUG events include additional metadata like the classname, line number of the code where the event was generated, file name where class was loaded, and more.  To get this rich metadata requires creating stackframes which incurs some performance impact on the system.  The advice is to go easy on INFO and DEBUG levels to us sparingly until you understand any potential impacts.  You might consider beginning by catching outliers.

**WARN**, Events log at WARN include only the primary event metadata.  No stackframe or optional event metadata.

**ERROR**, No events or metadata are logged.

To suppress an event type like PERMISSION for example, the following could be included in your log4j2.xml to exclude PERMISSION types.

```
   <!-- SUPPRESS NOISY PERMISSIONS FOR THE MOMENT. -->
   <Logger name="org.jvmxray.agent.driver.jvmxraysecuritymanager.events.permission" additivity="false" level="OFF"/>
```

# Interoperability with Web Application Logs

There are some general strategies for interoperability between JVMXRay logging and your web application.  Consider the following.

**JVMXRay shares your web application logs**, to log JVMXRay events using your current logging framework you need to know what framework your web application is using and include the SLF4J dependencies for your logging framework.  This will ensure JVMXRay uses your logging framework.  Keep in mind the log configuration file for JVMXRay will be your web applications log configuration file.

**JVMXRay logs are separate and distinct from web application logs**, to keep JVMXRay event logs separate from your web applications logs you need to know the logging framework your web application uses and configure JVMXRay to use another framework.  Include dependencies in the classpath of your server or use the maven jar with dependencies file generated by the build if it meets your requirements, (e.g., jvmxray-agent-0.0.1-jar-with-dependencies.jar).  The JVMXRay agent builds two jars one without dependencies and one with log4j2 dependencies.  If you want to use a different logging platform than log4j2 you will need to construct your own maven include with the proper dependencies for the logging platform you choose.

# Considerations & Limitations

Following are some considerations and limitations of JVMXRay.

**No policy enforcement support**, JVMXRay is an information collection technology. For now, we are taking baby steps, build everyone's experience with event processing, then perhaps take on bigger goals like future enforcement.

**java.lang.SecurityManager deprecation**, The Java team has announced the deprecation and future removal of SecurityManager.  Currently, JVMXRay uses Java SecurityManager as a means to gather security event data for logging.  At the time of this writing, only the latest versions of Java SE generate a warning in logs when SecurityManager used.  Eventually, SecurityManager will be removed but it's likely many years down the road. Even so, there is alternative migration paths available the projects considering.  For more information see the following, [JEP 411](https://openjdk.org/jeps/411) and [New candidate JEP: 411: Deprecate the Security Manager for Removal](https://mail.openjdk.org/pipermail/security-dev/2021-April/025486.html)
