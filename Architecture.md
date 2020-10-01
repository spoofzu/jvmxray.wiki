# Summary Architecture
JVMXRay functionality extends [java.lang.SecurityManager](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html) to monitor Java application access to protected resources.  A JVMXRay component, NullSecurityManger, is loaded into the JVM along with your application.  Generally, no user code improvements are required to use JVMXRay.  The NullSecurityManager works by extending an existing class in the Java security framework, [java.lang.SecurityManager](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html).  When your application server is started, the NullSecurityManager is loaded into your JVM via a command line switch.  Almost immediately, NullSecurityManager begins capturing security events and sending them to a centralized event server for processing.  JVMXRay decides the events to seen for processing according to user configuration as specified in [jvmxray.properties](https://github.com/spoofzu/jvmxray/blob/master/src/jvmxray.properties)

# Components
**NullSecurityManager**, Instance of the java.lang.SecurityManager that runs in the process space of your application.  Logs access to protected resources used by your application.

**Filter**, (In)(Ex)clude events based upon configurable criteria.  Used to shape event traffic to the most interesting events.  An unfiltered server can quickly overrun a server with resource requests so filtering is an important feature to limit events to the most relevant events defending your business interests.

**jvmxray.properties**, end-user configurable properties file.

**jvmxrayinstanceid.properties**, end-user configurable unique server identity.  The server creates a default identity at the directory specified by jvmxray.properties setting, jvmxray.event.nullsecuritymanager.directory, in the file indicated by,jvmxray.event.nullsecuritymanager.id.file.  Following is a sample file.
>      #JVMXRay Unique Server Identity
>      #Wed Jul 29 15:49:39 PDT 2020
>      id=3a62e1c1c91670b2-71d27040-1739cc455a5-8000

**JVMXrayServletContainer** Minimal implementation of J2EE container designed to support JVMXRayServlet and unit-testing on client.

# Package Organization

**org.owasp.jvmxray.driver**, contains NullSecurityManager implementation and supporting code.

**org.owasp.jvmxray.event**, event handling framework and implementation.

**org.owasp.jvmxray.exception**, jvmxray exceptions.

**org.owasp.jvmxray.api**, classes that provide the core jvmxray core implementation for capturing JVM events.

**org.owasp.jvmxray.filters**, classes that implement filtering to limit events to those of interest.  Designers may extend this code to filter events in new ways.

**org.owasp.jvmxray.util**, jvmxray utility classes for working with files, and properties, etc.

**org.owasp.jvmxray.api.test** jvmxray unit-test cases.

**org.owasp.jvmxray.server.test**, jvmxray test server used during unit-testing.

**org.owasp.jvmxray.adaptors**, (DEPRECATED, ADAPTERS NO LONGER SUPPORTED) These classes process previously captured events.  Different implementations are provided for handling events like logging to the console, event aggregation, etc.  Designers can extend these to create new adaptors like send events to your favorite SIEM or big data tools.

**org.owasp.jvmxray.adaptors.util**, (DEPRECATED, ADAPTERS NO LONGER SUPPORTED) Supporting code for adapters.


# Important Files

**jvmxray.properties**, configuration settings for JVMXRay.  Loaded via Java command line, <code>-Djvmxray.configuration=https://host:port/</code>.

**logback.xml**, configuration settings for Logback.  Hardcoded to load from, <code>./logback.xml</code>.

**org.owasp.jvmxray.driver.NullSecurityManager**, extends java.lang.SecurityManager and captures access to privileged resources.  Loaded via a Java command line switch to JVM being monitored, <code>-Djava.security.manager=org.owasp.jvmxray.driver.NullSecurityManager</code>. 

**org.owasp.jvmxray.server.test.JVMXRayServletContainer**, Minimal implementation of J2EE container designed to support JVMXRayServlet and unit-testing on client.  Not supported for other purposes.

**org.owasp.jvmxray.server.test.JVMXRayServlet**, J2EE servlet supporting features required for testing JVMXRay.

# Properties Configuration
JVMXRay configuration information is maintained in a Java properties file, [jvmxray.properties](https://github.com/spoofzu/jvmxray/blob/master/src/jvmxray.properties). Within the properties file System Properties and Environment variables may be used.  Variables may appear anywhere in the key or value of property keypairs.  Consider the following example setting,
>      #
>      # jvmxray base directory.  On OSX user.home resolves to
>      # /Users/milton
>      jvmxray.event.nullsecuritymanager.directory=${sys:user.home}/
When JVMXRay processes it's property file, it resolves all variables to values, and applies the settings.  If the setting exists, it's updated, and if not a new setting is added with the specified value.  Use caution to ensure keypairs are not misspelled or unpredictable operations may result.

See [properties file](https://github.com/spoofzu/jvmxray/blob/master/src/jvmxray.properties) for additional details.

# Filter Property Configuration
Following are the broader rules of filter behavior.
1. Filters are processed in order, *jvmxray.filterN*, where *N* is 1-500.
2. Each filter property will have one and only one events property, *jvmxray,filterN.events*.  These are the events that are assigned to filter.  Events types are provided in [Events & Metadata] (https://github.com/spoofzu/jvmxray/wiki/Events-&-Metadata).  Events are unique and must be assigned to a single filter.  
3.  Each filter property will have one and only one class property, *jvmxray,filterN.class*.  The event property will match the fully qualified classname of the filter desired.  These filters are loaded by reflection so you can design your own.  Each event type as provided in [Events & Metadata]
4.  Each filter property will have one and only one stacktrace property, *jvmxray,filterN.stacktrace*.  Acceptable values for stacktrace are: NONE, LIMITED, SOURCEPATH, or FULL.  Only one value may be assigned per each filter.  Ok, for different filters to have different stractrace assignments.  For example, it's likely most filtered will be assigned NONE and filters of interested FULL.
5.  Each filter property will have one and only one default property, *jvmxray,filterN.default*.  The default is 1 of 3 values, FilterAction.ALLOW, FilterAction.NEUTRAL, or FilterAction.DENY.  The meaning of this value is dependent upon the filter.

# Filter Order
1. Filters are processed in order, jvmxray.filter1-N.  When filters process events they may return 1 of 3 values, FilterAction.ALLOW, FilterAction.NEUTRAL, or FilterAction.DENY.
2. If a FilterAction.ALLOW or FilterAction.DENY is returned by a filter, filter operations are concluded.  Filters that don't care about the message should return FilterAction.NEUTRAL to let other filters process the event.
3. Any event that has passed through all filters, this is, FilterAction.NEUTRAL was returned by each filter then a default of FilterAction.DENY is returned and further processing on the event occurs.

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
JVMXRay is an information collection technology.  It's possible we may include enforcement features in the future.  For now, we are taking baby steps, build everyone's experience with event processing, then perhaps take on bigger goals.