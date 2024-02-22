
# Introduction
JVMXRay is an extensible platform designed for monitoring access to protected resources within Java applications, leveraging the Java Agent instrumentation feature and integrating with the Logback logging framework for robust event handling.

# Key Components and Features

**1. Java Agent Monitoring**
- Integrates with Java applications to monitor security events without the application directly generating log messages.

**2. Logback Integration**
- Utilizes Logback for logging security events, taking advantage of its comprehensive appender ecosystem.

**3. Namespace-Based Event Categorization**
- Events are organized under specific namespaces like `org.jvmxray.events.io.fileread`, streamlining targeted monitoring and assigned to Appenders in the usual way.

**4. Event Content and Filtering**
- In addition to message categorization you can also control the amount of metadata for each event type.  For instance, you may wish to log file write messages with full detail like class name and line number.  While logging other events with less detail or none at all.  For example, the following is a sample logback configuration instructing JVMXRay to log file io CRUD events like but suppress the noisey read file messages.
```
<logger name="org.jvmxray.events.io" level="DEBUG" additivity="false">
   <appender-ref ref="EVENTLOG" />
</logger>
<!-- Suppress file READ events. -->
<logger name="org.jvmxray.events.io.fileread" level="OFF"/>
<logger name="org.jvmxray.events.io.filereadwithcontext" level="OFF"/>
<logger name="org.jvmxray.events.io.filereadwithfiledescriptor" level="OFF"/>
```

**5. Enhanced Event Metadata**
- Logback’s message field is enriched with key-value pairs to provide detailed event metadata.

# Customization and Configuration

- **Agent Properties**
  - Most of the configuration is stored in logback.xml.  However, agents maintain a minimal set of properties to facilitate initialization.  For example, the agent.properties, which is created by default on startup if not present, looks something like this,
>   #JVMXRay Unique Agent Identity<br/>
>   #Mon Mar 27 20:42:22 CDT 2023<br/>
>   cat=unit-test<br/>
>   aid=045db2423ef7485e-40573590-18725e16a5e-8000<br/>

- **XML-Based Setup**
  - Configured through `logback.xml`, familiar to those accustomed to Logback, ensuring ease of use.

- **Fine-Grained Event Control**
  - Namespace definitions provide precise control over the types of events that are monitored and logged.

# Integration and Future Directions

- **Centralized Log Management Compatibility**
  - Ensures seamless integration with existing centralized log management systems.

- **Anticipated Enhancements**
  - Future plans include agent-side and server-side plugins for enhanced customization and centralized log aggregation, especially in cloud deployments.

# Performance Considerations

- **Efficient Resource Utilization**
  - Balances detailed monitoring with the efficient use of resources through careful configuration.

# Summary

JVMXRay stands as a comprehensive solution for security event monitoring in Java applications. It offers deep integration with Logback for flexible logging and supports a wide range of security events. Future enhancements promise to extend its capabilities further, ensuring JVMXRay remains a robust tool for Java security monitoring.

# Considerations & Limitations

Following are some considerations and limitations of JVMXRay.

**No policy enforcement support**, JVMXRay is an information collection technology. For now, we are taking baby steps, build everyone's experience with event processing, then perhaps take on bigger goals like future enforcement.

**java.lang.SecurityManager deprecation**, The Java team has announced the deprecation and future removal of SecurityManager.  Currently, JVMXRay uses Java SecurityManager as a means to gather security event data for logging.  At the time of this writing, only the latest versions of Java SE generate a warning in logs when SecurityManager used.  Eventually, SecurityManager will be removed but it's likely many years down the road. Even so, there is alternative migration paths available the projects considering.  For more information see the following, [JEP 411](https://openjdk.org/jeps/411) and [New candidate JEP: 411: Deprecate the Security Manager for Removal](https://mail.openjdk.org/pipermail/security-dev/2021-April/025486.html)
