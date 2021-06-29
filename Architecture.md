# Summary
JVMXRay functionality extends [java.lang.SecurityManager](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html) to monitor Java application access to protected resources.  A JVMXRay security manager component like RedSecurityManger, is loaded into the JVM along with your application using a command line switch.  The feature is a standard Java core feature and should be available with most application servers.  No user code improvements are required to use basic JVMXRay features.  JVMXRay security managers capture application security events in the JVM by extending an existing class in the Java security framework, [java.lang.SecurityManager](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html).  When your application server is started, JVMXRay's security manager implementation is loaded into your JVM.  Almost immediately, JVMXRay begins capturing security events.  It's up to you how you want to handle these security events.  Send them to a centralized event server for processing or capture them locally for easy testing and debugging.  You decide the type of events and how to handle them based upon configuration you specify see,[ jvmxrayclient.properties.](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/src/main/resources/jvmxrayclient.properties)

````
INFORMATION
JVMXRay diagram shows a general arrangement of the components and typical use.  JVMXRay may be
used with web applications, as show, but it can be used with Java applications designed for
other uses like desktop apps, vehicular systems, etc. 
````

![jvmxray-architecture](https://user-images.githubusercontent.com/8450615/123871305-6bf28400-d8e8-11eb-89e5-5acf823c9702.png)

# Components
**NullSecurityManager**, (DEPRECATED) Instance of the java.lang.SecurityManager that runs in the process space of your application.  Logs access to protected resources used by your application.

**RedSecurityManager**, Instance of the java.lang.SecurityManager that runs in the process space of your application.  Logs access to protected resources used by your application to the local file system.

**WhiteSecurityManager**, Instance of the java.lang.SecurityManager that runs in the process space of your application.  Sends JSON REST events to protected resources used by your application to backend server.  The server collects events across the applications centrally.

**Filter**, (In)(Ex)clude events based upon configurable criteria.  Used to shape event traffic to the most interesting events.  An unfiltered server can quickly overrun a server with resource requests so filtering is an important feature to limit events to the most relevant events defending your business interests.

**jvmxrayclient.properties**, end-user configurable properties file.

**jvmxrayinstanceid.properties**, end-user configurable unique server identity.  The server creates a default identity at the directory specified by jvmxray.properties setting, jvmxray.event.nullsecuritymanager.directory, in the file indicated by,jvmxray.event.nullsecuritymanager.id.file.  Following is a sample file.
>      #JVMXRay Unique Server Identity
>      #Wed Jul 29 15:49:39 PDT 2020
>      id=3a62e1c1c91670b2-71d27040-1739cc455a5-8000

**JVMXrayServletContainer** Minimal implementation of J2EE container designed to support JVMXRayServlet and unit-testing on client.

# Package Organization

**org.jvmxray.driver**, core implementation and supporting code.

**org.jvmxray.event**, (DEPRECATED) previously included event implementation code.  No longer relevant.

**org.jvmxray.exception**, jvmxray exceptions.

**org.jvmxray.api**, classes that provide the core jvmxray core implementation for capturing JVM events.

**org.jvmxray.filters**, classes that implement filtering to limit events to those of interest.  Designers may extend this code to filter events in new ways.

**org.jvmxray.util**, jvmxray utility classes for working with files, and properties, etc.

**org.jvmxray.api.test** jvmxray unit-test cases.

**org.jvmxray.server.test**, jvmxray test server used during unit-testing.

**org.jvmxray.adaptors**, (DEPRECATED, ADAPTERS NO LONGER SUPPORTED) These classes process previously captured events.  Different implementations are provided for handling events like logging to the console, event aggregation, etc.  Designers can extend these to create new adaptors like send events to your favorite SIEM or big data tools.

**org.jvmxray.adaptors.util**, (DEPRECATED, ADAPTERS NO LONGER SUPPORTED) Supporting code for adapters.


# Important Files

**[jvmxrayclient.properties.](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/src/main/resources/jvmxrayclient.properties)**, configuration settings for JVMXRay agents.  Loaded via Java command line, <code>-Djvmxray.configuration=https://host:port/</code>.

**[jvmxrayserver.properties](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-collector/src/main/resources/jvmxrayserver.properties)**, configuration settings for the JVMXRay server.  Due to the server requirements being different than client, the properties for the server are different than agents.  The server properties are loaded from the classpath.

**[logback.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-collector/logback.xml)**, configuration settings for Logback.  Only used on a server and loaded from the classpath, <code>./logback.xml</code>.

**[org.jvmxray.server.test.JVMXRayServletContainer](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-collector/src/main/java/org/jvmxray/collector/JVMXRayServletContainer.java)**, Minimal implementation of J2EE container designed to support JVMXRayServlet and unit-testing on client.  All the contain code, request, response, etc are consider throwaway code to make running the servlet (a test) easy for developers.  No complex servers to setup, debugging in IDE's easier, etc.  None of the partial J2EE implementation is supported for any other purpose.

**[org.jvmxray.server.test.JVMXRayServlet](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-collector/src/main/java/org/jvmxray/collector/JVMXRayServlet.java)**, J2EE servlet supporting features required for testing JVMXRay.

# Properties Configuration
JVMXRay configuration information is maintained in a Java properties file, [jvmxray.properties](https://github.com/spoofzu/jvmxray/blob/master/src/jvmxray.properties). Within the properties file System Properties and Environment variables may be used.  Variables may appear anywhere in the key or value of property keypairs.  Consider the following example setting,
>      #
>      # jvmxray base directory.  On OSX user.home resolves to
>      # /Users/milton
>      jvmxray.event.nullsecuritymanager.directory=${sys:user.home}/
When JVMXRay processes its property file, it resolves all variables to values, and applies the settings.

See [properties file](https://github.com/spoofzu/jvmxray/blob/master/src/jvmxray.properties) for additional details.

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