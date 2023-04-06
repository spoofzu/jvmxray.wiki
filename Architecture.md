
# Summary
JVMXRay is a technology that's useful to monitor application activities to protected resources.  As the application access protected resources (files, sockets, packages, system properties, etc) JVMXRay is watching.  When an event occurs various metadata about the event is put into a log message and sent using SLF4J.  SLF4j is a lightweight logging facade that allows JVMXRay logs to be integrated with your current application logs or alternatively capture events distinctly to separate from application logs.  Since JVMXRay uses SLF4J you can bind to popular logging frameworks you probably already have experience using like log4j, log4j2, logback, and Java logging.  Like any logging system is easy to bring a system to it's knees by logging too much detail.  To capture the appropriate amount of log traffic JVMXRay makes use of available features in logging frameworks like assigning events to namespaces for easy handling and message priorities; for example, want to see more event data log events at DEBUG and INFO.  Want to see less metadata for your events? Log at higher levels like WARN or ERROR.  All familiar concepts and challenges to staff that tune application logging today.  Generally, anything your use to doing with your existing log messages you can likely do with events from JVMXRay since an event is a log message.

````
INFORMATION
The following diagram shows how JVMXRay fits into a web application and how it integrates into existing logging technology.
````

![jvmxrayarchitecture](https://user-images.githubusercontent.com/8450615/230442589-40579b2a-977a-49f6-b84a-9fe764e087e6.jpg)

# Components
**Injector**, The injector deploys a code package (e.g., agent) into a target process based on, PID or PID file.

**JVMXRay agent**, Agent injected dynamically into a target process (by the injector). Sets up the code for monitoring.

**JVMXRay deployment package**, Code package for monitoring a Java applications access to protected resources.  Most often this is a web server but it could by any JVM it's desired to monitor.

**log4j2.xml and logback.xml**, Standard logging platform configuration files used by log4j to configure the scope and depth of events to monitor.

**jvmxrayinstanceid.properties**, end-user configurable unique server identity.  The server creates a default identity at the directory specified by jvmxray.properties setting.  Following is a sample file.
>   #JVMXRay Unique Agent Identity
>   #Mon Mar 27 20:42:22 CDT 2023
>   cat=unit-test
>   aid=045db2423ef7485e-40573590-18725e16a5e-8000
The hash marks indicate a Java property comment.  _cat_, is the category of the agent.  In this case, I've selected "unit-test".  It's sometimes handy to handle unit test, test, and production environments differently when reporting.  _aid_, is the application id, which is the unique identity assigned to the agent upon initialization.  If the file is deleted for any reason, a new identity and file will be created.

# Package Organization

**org.jvmxray.agent.driver**, Core agent implementation and supporting code.

**org.jvmxray.agent.event**, Agent event metadata POJO.

**org.jvmxray.agent.ui**, User interface for the agent debug feature.

**org.jvmxray.util**, JVMXRay utility classes for working with files, and properties, etc.

# Important Files

**[logback-src.xml](https://github.com/spoofzu/jvmxray/tree/master/jvmxray-agent/src/main/resources/logback-src.xml)** and [log4j2-src.xml](https://github.com/spoofzu/jvmxray/tree/master/jvmxray-agent/src/main/resources/log4j2-src.xml)**, two sample configurations for popular frameworks Logback and Log4j2.  Note: these files have been renamed so as not to be accidently loaded at runtime.  It's recommended to copy the desired file to a place in your classpath and rename appropriately (e.g., logback.xml, log4j2.xml).

**jvmxray-agent-0.0.1.jar** and **jvmxray-agent-0.0.1-jar-with-dependencies.jar**, the project produces two jars.  The first *0.0.1.jar is only the project files and the later is the project files along with SLF4J and bindings for logback.  If you want to use another SLF4J binder, for log4j2 for example, you will need to update the agents [pom.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/pom.xml) and include the bindings for log4j2 or include them in the target's classpath (e.g., your web application server).

#Logging Namespace Assignments
SLF4J frameworks log messages using loggers that are associated with hierarchical namespaces.  The namespaces are useful means to control what is logged and the disposition or handing of the message traffic.  JVMXRay makes use of the following namespace convensions when logging events.
**org.jvmxray.agent.driver.jvmxraysecuritymanager.events** All JVMXRay events are associated with the events namespace.
**org.jvmxray.agent.driver.jvmxraysecuritymanager.events** All JVMXRay events are associated with the events namespace.
**org.jvmxray.agent.driver.jvmxraysecuritymanager.events** All JVMXRay events are associated with the events namespace.
**org.jvmxray.agent.driver.jvmxraysecuritymanager.events** All JVMXRay events are associated with the events namespace.



**Example Default Properties Assignments**
Each operating system type and software supports different settings.  The settings provided and values may be different on your server.  Check your operating system/servers documentation for additional details.  The following provides a sample of assignments on an OSX system.
>      Env, PATH=/usr/bin:/bin:/usr/sbin:/sbin
>      Env, SHELL=/bin/bash
>      Env, JAVA_MAIN_CLASS_77482=org.eclipse.jdt.internal.junit.runner.RemoteTestRunner
>      Env, SQLITE_EXEMPT_PATH_FROM_VNODE_GUARDS=/Users/milton/Library/WebKit/Databases
>      Env, USER=milton
>      Env, TMPDIR=/var/folders/zb/lw89d2ms76x75zfy_8btv4l40000gn/T/
>      Env, SSH_AUTH_SOCK=/private/tmp/com.apple.launchd.GyTYdnsqks/Listeners
>      Env, XPC_FLAGS=0x0
>      Env, JAVA_STARTED_ON_FIRST_THREAD_64836=1
>      Env, __CF_USER_TEXT_ENCODING=0x1F5:0x0:0x0
>      Env, APP_ICON_64836=../Resources/Eclipse.icns
>      Env, LOGNAME=milton
>      Env, XPC_SERVICE_NAME=org.eclipse.platform.ide.1320
>      Env, HOME=/Users/milton
>      System, gopherProxySet=false
>      System, awt.toolkit=sun.lwawt.macosx.LWCToolkit
>      System, java.specification.version=11
>      System, sun.cpu.isalist=
>      System, sun.jnu.encoding=UTF-8
>      System, java.class.path=/Users/milton/eclipse-workspace/JVMXRay/target/test-classes:/Users/milton/eclipse-workspace/JVMXRay/target/classes:/Users/milton/.m2/repository/org/owasp/security-logging-logback/1.1.6/security-logging-logback-1.1.6.jar:/Users/milton/.m2/repository/org/owasp/security-logging-common/1.1.6/security-logging-common-1.1.6.jar:/Users/milton/.m2/repository/org/slf4j/slf4j-api/1.7.25/slf4j-api-1.7.25.jar:/Users/milton/.m2/repository/ch/qos/logback/logback-classic/1.2.0/logback-classic-1.2.0.jar:/Users/milton/.m2/repository/ch/qos/logback/logback-core/1.2.0/logback-core-1.2.0.jar:/Users/milton/.m2/repository/commons-codec/commons-codec/1.11/commons-codec-1.11.jar:/Users/milton/.m2/repository/javax/servlet/javax.servlet-api/4.0.1/javax.servlet-api-4.0.1.jar:/Users/milton/.m2/repository/junit/junit/4.12/junit-4.12.jar:/Users/milton/.m2/repository/org/hamcrest/hamcrest-core/1.3/hamcrest-core-1.3.jar:/Applications/Eclipse.app/Contents/Eclipse/configuration/org.eclipse.osgi/636/0/.cp:/Applications/Eclipse.app/Contents/Eclipse/configuration/org.eclipse.osgi/635/0/.cp
>      System, java.vm.vendor=Oracle Corporation
>      System, sun.arch.data.model=64
>      System, java.vendor.url=http://java.oracle.com/
>      System, user.timezone=America/Los_Angeles
>      System, os.name=Mac OS X
>      System, java.vm.specification.version=11
>      System, sun.java.launcher=SUN_STANDARD
>      System, user.country=US
>      System, sun.boot.library.path=/Library/Java/JavaVirtualMachines/jdk-11.0.1.jdk/Contents/Home/lib
>      System, sun.java.command=org.eclipse.jdt.internal.junit.runner.RemoteTestRunner -version 3 -port 63090 -testLoaderClass org.eclipse.jdt.internal.junit4.runner.JUnit4TestLoader -loaderpluginname org.eclipse.jdt.junit4.runtime -classNames org.owasp.jvmxray.api.test.NullSecurityManagerTest
>      System, http.nonProxyHosts=local|*.local|169.254/16|*.169.254/16
>      System, jdk.debug=release
>      System, sun.cpu.endian=little
>      System, user.home=/Users/milton
>      System, user.language=en
>      System, java.specification.vendor=Oracle Corporation
>      System, java.version.date=2018-10-16
>      System, java.home=/Library/Java/JavaVirtualMachines/jdk-11.0.1.jdk/Contents/Home
>      System, file.separator=/
>      System, java.vm.compressedOopsMode=Zero based
>      System, line.separator=
>      System, java.specification.name=Java Platform API Specification
>      System, java.vm.specification.vendor=Oracle Corporation
>      System, java.awt.graphicsenv=sun.awt.CGraphicsEnvironment
>      System, sun.management.compiler=HotSpot 64-Bit Tiered Compilers
>      System, ftp.nonProxyHosts=local|*.local|169.254/16|*.169.254/16
>      System, java.runtime.version=11.0.1+13-LTS
>      System, user.name=milton
>      System, path.separator=:
>      System, os.version=10.15.6
>      System, java.runtime.name=Java(TM) SE Runtime Environment
>      System, file.encoding=UTF-8
>      System, java.vm.name=Java HotSpot(TM) 64-Bit Server VM
>      System, java.vendor.version=18.9
>      System, java.vendor.url.bug=http://bugreport.java.com/bugreport/
>      System, java.io.tmpdir=/var/folders/zb/lw89d2ms76x75zfy_112321gn/T/
>      System, java.version=11.0.1
>      System, user.dir=/Users/milton/eclipse-workspace/JVMXRay
>      System, os.arch=x86_64
>      System, java.vm.specification.name=Java Virtual Machine Specification
>      System, java.awt.printerjob=sun.lwawt.macosx.CPrinterJob
>      System, sun.os.patch.level=unknown
>      System, java.library.path=/Users/milton/Library/Java/Extensions:/Library/Java/Extensions:/Network/Library/Java/Extensions:/System/Library/Java/Extensions:/usr/lib/java:.
>      System, java.vendor=Oracle Corporation
>      System, java.vm.info=mixed mode
>      System, java.vm.version=11.0.1+13-LTS
>      System, sun.io.unicode.encoding=UnicodeBig
>      System, java.class.version=55.0
>      System, socksNonProxyHosts=local|*.local|169.254/16|*.169.254/16

# Filter Property Configuration
Following are the broader rules of filter behavior.
1. Filters are processed in order, *jvmxray.filterN*, where *N* is 1-500.
2. Each filter property will have one and only one events property, *jvmxray,filterN.events*.  These are the events that are assigned to filter.  Events types are provided in [Events & Metadata] (https://github.com/spoofzu/jvmxray/wiki/Events-&-Metadata).  Events are unique and must be assigned to a single filter.  
3.  Each filter property will have one and only one class property, *jvmxray,filterN.class*.  The event property will match the fully qualified classname of the filter desired.  These filters are loaded by reflection so you can design your own.  Each event type as provided in [Events & Metadata]
4.  Each filter property will have one and only one stacktrace property, *jvmxray,filterN.stacktrace*.  Acceptable values for stacktrace are: NONE, LIMITED, SOURCEPATH, or FULL.  Only one value may be assigned per each filter.  Ok, for different filters to have different stractrace assignments.  For example, it's likely most filtered will be assigned NONE and filters of interested FULL.
5.  Each filter property will have one and only one default property, *jvmxray,filterN.default*.  The default is 1 of 3 values, FilterAction.ALLOW, FilterAction.NEUTRAL, or FilterAction.DENY.  The meaning of this value is dependent upon the filter.

# Filter Order
1. Filters are processed in order, jvmxray.filter1-N.  When filters process events they may return 1 of 3 values, FilterAction.ALLOW, FilterAction.NEUTRAL, or FilterAction.DENY.
2. If a FilterAction.ALLOW or FilterAction.DENY is returned by a filter, the event will be processed or suppressed, respectively.  If your designing a filters and, after inspecting an event, you decide to let another filter continue processing on the message then your filter must return FilterAction.NEUTRAL.  A result of FilterAction.NEUTRAL provides other filters an opportunity to process the event.
3. Any event that has passed through all filters, this is, each filter returned FilterAction.NEUTRAL.  A default action of FilterAction.ALLOW is returned and event is processed.
Absent any matching filter assignment, the default action is to process events.  Without filter rules, all events will be processed.

# Available Filters - NullFilter
The Nullfilter performs no filtering action.  Any events specified in the events specification are handled according to the filter default specification.  For example, if the FILE_READ event and the default is ALLOW file reads will be reported.

# Available Filters - StringFilter
StringFilter builds upon the features of NullFilter but also includes some filtering capabilities.  3 filtering features are provided, *startswith*, for matching against the start of strings.  *endswith*, for matching the ends of strings.  *matches*, for matching on Java Regular Expressions.  Criteria are optional and processed in order, *jvmxray.filterN.startswithC*.  Where *C* is a number from 1 to 100. For more information about filtering criteria see the method notes with [java.lang.String](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/String.html#matches(java.lang.String)). Finally, an optional filter criteria specifies an event field for the criteria.  The number of fields available depend upon the event type but they may be visually identified by the type of event as in the following sample event,

```
CONSOLEADAPTOR 2020-02-25 17:00:19 PST PERMISSION, n=setIO, a=, cn=java.lang.RuntimePermission
``` 

# Limitations

Following are some limitations of JVMXRay.

**No policy enforcement support**<br/>
JVMXRay is an information collection technology.  It's possible we may include enforcement features in the future.  For now, we are taking baby steps, build everyone's experience with event processing, then perhaps take on bigger goals like future enforcement.