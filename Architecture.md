# Summary Architecture
JVMXRay functionality is physically organized around collection of events and processing events.  When collecting events a JVMXRay component, NullSecurityManger, is loaded into the JVM.  The NullSecurityManager extends an existing class in the Java security framework, [java.lang.SecurityManager](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html).  The extension is loaded into the application servers process via a JVM command line switch.  When loaded, NullSecurityManager begins to capture events to a local [SQLite*](https://sqlite.org/index.html) database which is used as a cache.  To process these cached events, users start an adaptor process.  Several adaptors are provided to handle events based upon project requirements like, console logging, logback logging, Java logging, etc.  Once started the adaptors begin processing queued events.  As events are logged they are removed from the queue.  Various features for managing the queue are provided.  Because capture of events and processing events are handled discretely, it's possible to restart adaptors or change adaptor implementations without loosing queued event data.

* SQLite is a free and open-source product provided and [licensed by Hwaci](https://sqlite.org/copyright.html).  Developers of jvmxray do not use SQLite directly but it's a required internal component of JVMXRay.

# Package Organization

**org.owasp.jvmxray.adaptors**, These classes process previously captured events.  Different implementations are provided for handling events like logging to the console, event aggregation, etc.  Designers can extend these to create new adaptors like send events to your favorite SIEM or big data tools.

**org.owasp.jvmxray.adaptors.util**, Supporting code for adaptors.

**org.owasp.jvmxray.api**, classes that provide the core jvmxray core implementation for capturing JVM events.

**org.owasp.jvmxray.filters**, classes that implement filtering to limit events to those of interest.  Designers may extend this code to filter events in new ways.

**org.owasp.jvmxray.util**, jvmxray utility classes for working with files, db's, and properties, etc.

**jvmxray.properties**, configuration settings for JVMXRay.

# General Property Configuration
General configuration information is maintained in file, [jvmxray.properties](https://github.com/spoofzu/jvmxray/blob/master/src/jvmxray.properties).  See file for additional details.

# Filter Property Configuration
Following are the broader rules of filter behavior.
1. Filters are processed in order, *jvmxray.filterN*, where *N* is 1-500.
2. Each filter property will have one and only one events property, *jvmxray,filterN.events*.  These are the events that are assigned to filter.  Events types are provided in [Events & Metadata] (https://github.com/spoofzu/jvmxray/wiki/Events-&-Metadata).  Events are unique and must be assigned to a single filter.  
3.  Each filter property will have one and only one class property, *jvmxray,filterN.class*.  The event property will match the fully qualified classname of the filter desired.  These filters are loaded by reflection so you can design your own.  Each event type as provided in [Events & Metadata]
4.  Each filter property will have one and only one default property, *jvmxray,filterN.default*.  The default is 1 of 3 values, FilterAction.ALLOW, FilterAction.NEUTRAL, or FilterAction.DENY.  The meaning of this value is dependent upon the filter.

# Filter Order
1. Filters are processed in order, jvmxray.filter1-N.  When filters process events they may return 1 of 3 values, FilterAction.ALLOW, FilterAction.NEUTRAL, or FilterAction.DENY.
2. If a FilterAction.ALLOW or FilterAction.DENY is returned by a filter, filter operations are concluded.  Filters that don't care about the message should return FilterAction.NEUTRAL to let other filters process the event.
3. Any event that has passed through all filters, this is, FilterAction.NEUTRAL was returned by each filter then a default of FilterAction.DENY is returned and further processing on the event occurs.

# Available Filters
**NullFilter** This filter performs no filtering action.  Any events specified in the events specification are handled according to the filter default specification.  For example, if the FILE_READ event and the default is ALLOW file reads will be reported.

**StringFilter** String filter builds upon the features of NullFilter but also includes some filtering capabilities.  3 filtering features are provided, *startswith*, for matching against the start of strings.  *endswith*, for matching the ends of strings.  *matches*, for matching on Java Regular Expressions.  Criteria are optional and processed in order, *jvmxray.filterN.startswithC*.  Where *C* is a number from 1 to 100. For more information about filtering criteria see the method notes with [java.lang.String](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/String.html#matches(java.lang.String)). Finally, an optional filter criteria specifies an event field for the criteria.  The number of fields available depend upon the event type but they may be visually identified by the type of event as in the following sample event,

```
CONSOLEADAPTOR 2020-02-25 17:00:19 PST PERMISSION, n=setIO, a=, cn=java.lang.RuntimePermission
```

Skip over the event preamble, *CONSOLEADAPTOR 2020-02-25 17:00:19 PST PERMISSION*.  All event metadata is preceded by a key.  The first field begins at n=setIO. n is the key and this field is index 0.  The next is a=.  which is field 1, and has no assigned value in the example.  Field 2 is the Permission class.  Field 4 is the call stack information if present. 

# Limitations

Following are some limitations of JVMXRay.

**No policy enforcement support**<br/>
JVMXRay is an information collection technology.  It's possible we may include enforcement features in the future.  For now, we are taking baby steps, build everyone's experience with event processing, then perhaps take on bigger goals.