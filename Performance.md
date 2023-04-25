
Logging performance for frameworks like log4j2, logback, Java util logging are covered exhaustively elsewhere.  The following describes the JVMXRay specifics that can impact performance.

# General Strategies  

**Don't capture events you don't need**

Constrain the number of event types to only the events of interest.

**Log events at DEBUG or INFO sparingly** 

Logging namespaces assigned to DEBUG or INFO cause stacktraces to be generated.  Generating stacktraces increases overhead.  So setting the broader events namespace,

> org.jvmxray.agent.driver.jvmxraysecuritymanager.events

to INFO/DEBUG would likely be a bad idea.  But setting,

> org.jvmxray.agent.driver.jvmxraysecuritymanager.events.system.exit 

Should be INFO should be ok.  The exit event is only generated when exiting the app, very infrequent.  Ok, that's a little too obvious of an example.  Let's say you want to track read file events which is more challenging.  To do this, you will need to turn on INFO logging to the read file namespace like the following,

```
<Logger name="org.jvmxray.agent.driver.jvmxraysecuritymanager.events.io.fileread" additivity="false" level="INFO"/>
```

This will turn on stackframes meta for fileread.  Creating stackframes incurs a performance impact for generating the stackframes.  However, if you don't need to print all the frames.  You can limit the event meta logged to only meta in your applications packages.  Consider the following logback setting improvement,

```
<appender name="nullsville" class="ch.qos.logback.core.NullAppender">
  <filter class="ch.qos.logback.core.filter.RegexFilter">
    <pattern>.*your\.package\.spec\..*</pattern>
    <onMatch>ACCEPT</onMatch>
    <onMismatch>DENY</onMismatch>
  </filter>
  <encoder class="org.jvmxray.logging.contrib.CSVEncoder">
    <layout class="ch.qos.logback.classic.PatternLayout">
      <pattern>${MSG_FMT_MACHINE}</pattern>
    </layout>
  </encoder>
</appender>
<!-- Log at WARN level.  Simple events with low meta. -->
<logger name="org.jvmxray.agent.driver.jvmxraysecuritymanager.events.io.fileread" level="DEBUG" additivity="false">
  <appender-ref ref="nullsville" />
</logger>
```
The previous constrains the stacktrace meta logged to only your code package.  This incurs stackframe generation overhead for each read operation but only the IO impact of the events that are logged (e.g., your code package).  Everything else is sent to nullsville.  The CSVEncoder in the example is to ensure any commas in the data are properly escaped when logged, required for logback.
