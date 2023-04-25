
# Summary
JVMXRay is a technology useful for monitoring web application activities to protected resources.  Throughout the operational lifecycle of a running web application it uses many protected resources like, files, sockets, code packages, etc.  JVMXRay monitors these events and logs them as messages using popular logging frameworks.  When an event occurs, various metadata about the event is put into a log message and sent using SLF4J.

SLF4j is a lightweight logging facade integrating JVMXRay events into your current application logging solution or alternatively capturing security events to separate logs entirely.  SLF4J you can bind to popular logging frameworks you probably already have experience using like log4j, log4j2, logback, and Java logging.  Like today's popular logging systems, is easy to bring a system to it's knees by logging too much detail.  To capture the appropriate amount of event traffic, JVMXRay makes use of available features in logging frameworks like assigning events to namespaces for easy handling and message priorities; for example, want to see more event data then log events at DEBUG and INFO levels.  Want to see less metadata for your events? Log at higher levels like WARN or ERROR. 

Most technical staff are familiar with these logging frameworks, managing logs, challenges like log centralization, etc.  Generally, anything your doing with your current log messages can likely be extended to JVMXRay events.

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

**log4j2.xml and logback.xml**, Standard logging platform configuration files used by log4j to configure the scope and depth of events to monitor.  The build of JVMXRay configuation is stored as logging configuration.  Either in your servers log configuration or a dedicated configuration.

**jvmxrayinstanceid.properties**, end-user configurable unique server identity.  The server creates a default identity at the directory specified by jvmxray.properties setting.  Following is a sample file.
>   #JVMXRay Unique Agent Identity<br/>
>   #Mon Mar 27 20:42:22 CDT 2023<br/>
>   cat=unit-test<br/>
>   aid=045db2423ef7485e-40573590-18725e16a5e-8000<br/>

The hash marks indicate a Java property comment.  <code>cat</code>, is the category of the agent.  In this case, I've selected "unit-test".  It's sometimes handy to handle unit test, test, and production environments differently when reporting.  <code>aid</code>, is the application id, which is the unique identity assigned to the agent upon initialization.  If the file is deleted for any reason, a new identity and file will be created.

# Package Organization

**org.jvmxray.agent.driver**, Core agent implementation and supporting code.

**org.jvmxray.agent.event**, Agent event metadata POJO.

**org.jvmxray.agent.ui**, User interface for the agent debug feature.

**org.jvmxray.util**, JVMXRay utility classes for working with files, and properties, etc.

# Important Files

**[log4j2.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/src/main/resources/log4j2.xml)**.  The log configuration file for log4j2.  It controls the defaults when running unit tests, etc.  It's likely you will need to develop something different for your production systems.

**jvmxray-agent-0.0.1.jar** and **jvmxray-agent-0.0.1-jar-with-dependencies.jar**, the project produces two jars.  The first *0.0.1.jar is only the project files and the later is the project files along with SLF4J and bindings for log4j2.  If you want to use logback you will need to comment out the current log4j2 dependencies and uncomment the logback dependencies in the projects [pom.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/pom.xml) file.

# Logging Namespace Assignments

SLF4J frameworks log messages using loggers that are associated with hierarchical namespaces.  The namespaces are useful means to control what is logged and the disposition or handing of the message traffic.  JVMXRay makes use of the following namespace conventions when logging events.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events**, All JVMXRay events are associated with the events namespace.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.access.accesssecurity**, Namespace assigned to JVMXRay event type, ACCESS_SECURITY.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.access.accessthread**, Namespace assigned to JVMXRay event type, ACCESS_THREAD.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.access.accessthreadgroup**, Namespace assigned to JVMXRay event type, ACCESS_THREADGROUP.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.clz.classloadercreate**, Namespace assigned to JVMXRay event type, CLASSLOADER_CREATE.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.system.exit**, Namespace assigned to JVMXRay event type, EXIT.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.sox.factory**, Namespace assigned to JVMXRay event type, FACTORY.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.io.filedelete**, Namespace assigned to JVMXRay event type, FILE_DELETE.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.io.fileexecute**, Namespace assigned to JVMXRay event type, FILE_EXECUTE.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.io.fileread**, Namespace assigned to JVMXRay event type, FILE_READ.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.io.filereadwithcontext**, Namespace assigned to JVMXRay event type, FILE_READ_WITH_CONTEXT.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.io.filereadwithfiledescriptor**, Namespace assigned to JVMXRay event type, FILE_READ_WITH_FILEDESCRIPTOR.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.io.filewrite**, Namespace assigned to JVMXRay event type, FILE_WRITE.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.io.filewritewithfiledescriptor**, Namespace assigned to JVMXRay event type, FILE_WRITE_WITH_FILEDESCRIPTOR.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.system.link**, Namespace assigned to JVMXRay event type, LINK.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.clz.packageaccess**, Namespace assigned to JVMXRay event type, PACKAGE_ACCESS.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.clz.packagedefine**, Namespace assigned to JVMXRay event type, PACKAGE_DEFINE.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.grant.permission**, Namespace assigned to JVMXRay event type, PERMISSION.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.grant.permissionwithcontext**, Namespace assigned to JVMXRay event type, PERMISSION_WITH_CONTEXT.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.system.print**, Namespace assigned to JVMXRay event type, PRINT.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.system.propertiesany**, Namespace assigned to JVMXRay event type, PROPERTIES_ANY.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.system.propertiesnamed**, Namespace assigned to JVMXRay event type, PROPERTIES_NAMED.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.sox.socketaccept**, Namespace assigned to JVMXRay event type, SOCKET_ACCEPT.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.sox.socketconnect**, Namespace assigned to JVMXRay event type, SOCKET_CONNECT.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.sox.socketconnectwithcontext**, Namespace assigned to JVMXRay event type, SOCKET_CONNECT_WITH_CONTEXT.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.sox.socketmulticast**, Namespace assigned to JVMXRay event type, SOCKET_MULTICAST.

**org.jvmxray.agent.driver.jvmxraysecuritymanager.events.sox.socketmulticastwithttl**, Namespace assigned to JVMXRay event type, SOCKET_MULTICAST_WITH_TTL.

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
