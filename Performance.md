# TO BE UPDATED APR2025 MILTON

Logging performance for frameworks like log4j2, logback, Java util logging are covered exhaustively elsewhere.  The following describes the JVMXRay specifics that can impact performance.

# General Strategies  

**Don't capture events you don't need**

Constrain the number of event types to only the events of interest.

**Log events at TRACE sparingly** 

Logging namespaces assigned to TRACE cause stacktraces to be generated.  Generating stacktraces increases overhead.  So setting the broader events namespace,

> org.jvmxray.events

to TRACE will almost certainly be a bad.  But setting,

> org.jvmxray.events.system.exit 

To TRACE is fine.  The exit event is only generated when exiting the app, very infrequent.  Ok, that's a little too obvious of an example.  Let's say you want to track read file events which is more challenging.  To do this, you will need to turn on INFO logging to the read file namespace like the following,

```
<!-- A bad idea for discussion purposes -->
<Logger name="org.jvmxray.events.io.fileread" additivity="false" level="TRACE"/>
```

This will turn on stackframes meta for fileread events.  Consider how many files your web application server stack reads, not only your app, but the entire stack.  Creating stackframes incurs a performance impact for generating the stackframes.  

**TODO: Following is inaccurate and requires update.**

However, if you don't need to print all the frames.  You can limit the event meta logged to only meta in your applications packages.  Consider the following logback setting improvement,

```
<appender name="console" class="ch.qos.logback.core.ConsoleAppender">
  <filter class="ch.qos.logback.core.filter.RegexFilter">
    <pattern>.*your\.package\.spec\..*</pattern>
    <onMatch>ACCEPT</onMatch>
    <onMismatch>DENY</onMismatch>
  </filter>
  ...
</appender>

```

The previous constrains the stacktrace meta logged to only your code package.  This incurs stackframe generation overhead for each read operation but only the IO impact of the events that are logged (e.g., your code package).  Everything else is sent to nullsville.  The CSVEncoder in the example is to ensure any commas in the data are properly escaped when logged, required for logback.
