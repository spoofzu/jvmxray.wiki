# Spring Boot v2.2.0.RELEASE, Spring v5.2.0.RELEASE
Tried testing WebGoat with SprintBoot and couldn't get it to work.  Looks like a SpringBoot problem using security manager but waiting on the team.  A ticket was opened that captures the details.

[SpringBoot Error With SecurityManager and AllPermission #24550](https://github.com/spring-projects/spring-framework/issues/24550)

# Tomcat Version 9
Following provides a method to run Tomcat examples with JVMXRay.
1) Download and install Tomcat per their instructions.
2) Create a file in Tomcat's CATALINA_HOME\\bin directory named, setenv.sh.
3) Copy the following to setenv.sh.
```
export CATALINA_HOME="/Users/milton/Tomcat/apache-tomcat-9.0.31"
export CATALINA_OPTS="-Djava.security.manager=org.owasp.jvmxray.adaptors.JVMXRayConsoleAdaptor"
export CLASSPATH=$CLASSPATH:$CATALINA_HOME/xlib/JVMXRay-0.0.1-SNAPSHOT.jar
```
4) In setenv.sh update CATALINA_HOME to your own Tomcat root.
5) In setenv.sh update the security manager in CATALINA_OPTS to be the adaptor you want to use.  The choice you make depends how you want to process the events.  Following are the adaptors you can choose,

System console: **org.owasp.jvmxray.adaptors.JVMXRayConsoleAdaptor**

Java logger use:  **org.owasp.jvmxray.adaptors.JVMXRayJavaLoggingAdaptor**

Logback use:  **org.owasp.jvmxray.adaptors.JVMXRayLogbackAdaptor**

JMX use: **org.owasp.jvmxray.adaptors.JVMXRayJMXAdaptor**

Aggregated events use: **org.owasp.jvmxray.adaptors.JVMXRayEventAggregatorAdaptor**

6) In CATALINA_HOME create a new xlib directory
7) Copy the JVMXRay-0.0.1-SNAPSHOT.jar into the CATALINA_HOME\\xlib directory.
8) Start Tomcat by the appropriate file for your OS, startup.bat, startup.sh, etc.  If Tomcat is running you will need to restart it for the changes to take effect.

# Configuring jvmxray.properties
Assuming you have completed the previous, you now can successfully start your project with jvmxray.  The next step is to select the events of interest you wish to capture.  The jar distribution includes a default jvmxray.properties.  Once you get up and running you will want to capture events that are interesting to you.  To do this you need to customize your jvmxray.properties file.

1) Download the latest [jvmxray.properties](https://github.com/spoofzu/jvmxray/blob/master/src/jvmxray.properties) file.  
2) Edit the file to capture the events of your interest.  
3) Change your classpath to include this new file.  Alternatively, you can include a URL to load if your configuration is web server hosted. 

**Mission Accomplished, Your Running JVMXRay!**