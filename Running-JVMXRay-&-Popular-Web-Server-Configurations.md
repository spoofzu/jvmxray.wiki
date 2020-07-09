# Tomcat Version 9
Following provides a method to run Tomcat examples with JVMXRay.
1) Download and install Tomcat per their instructions.
2) Create a file in Tomcat's CATALINA_HOME\\bin directory named, setenv.sh.
3) Copy the following to **setenv.sh**.  Identity is 1 by default, update with any String value of allowable characters [FileUtil.ALLOWED_CHAR](https://github.com/spoofzu/jvmxray/blob/master/src/org/owasp/jvmxray/util/FileUtil.java) to reflect application unique cloud instance identity.  Used to differentiate this servers events with others in the cloud.
```
export CATALINA_HOME="/Users/milton/Tomcat/apache-tomcat-9.0.31"
export CLASSPATH=$CLASSPATH:$CATALINA_HOME/xlib/JVMXRay-0.0.1-jar-with-dependencies.jar
export CATALINA_OPTS="$CATALINA_OPTS -Djava.security.manager=org.owasp.jvmxray.driver.NullSecurityManager"
export CATALINA_OPTS="$CATALINA_OPTS -Djvmxray.event.nullsecuritymanager.server.identity=1"
```
4) In setenv.sh update CATALINA_HOME to your own Tomcat root.
5) In CATALINA_HOME create a new xlib directory
6) Copy the JVMXRay-0.0.1-jar-with-dependencies.jar into the CATALINA_HOME\\xlib directory.
7)  Configuring jvmxray.properties.  The next step is to select the events of interest you wish to capture.  The jar distribution includes a default jvmxray.properties.  The jvmxray.properties initial configuration settings will work with the Tomcat examples.  Once your successful getting Tomcat examples to work you will likely need to revisit these settings for a larger deployment.  If you want to put the configuration file on your server, no need to unzip your jar, the latest [jvmxray.properties](https://github.com/spoofzu/jvmxray/blob/master/src/jvmxray.properties) file is available in source.  
8) Optional, you can the jvmxray.properties to capture other events.  If you refer to a jvmxray.properties file outside the jar you will need to pass the fully qualified name (URL or file) in the setting, {jvmxray.configuration}, normally a -D option you pass in your CATALINA_OPTS. 
9) Start Tomcat.  

You should now be capturing events at the location specified in the property, jvmxray.event.nullsecuritymanager.spool.directory.  Keep in mind, that although the events are queued but not available until they are processed.  Next, we need to run an adaptor.

# Running an Adaptor
1) Optional, jvmxray configuration.  The configuration for your adaptor can be the same file you use for your server, the default as provided in the JAR, or another you specify.
2) Run the adaptor of choice. The specific command line is based upon operating system but the following will work for testing default jvmxray.properties on *NIX systems, 
```
java -classpath .:* org.owasp.jvmxray.adaptors.JVMXRayConsoleAdaptor.
```
The command line it's executed within the same folder as the jvmxray jar (JVMXRay-0.0.1-jar-with-dependencies).

**Mission Accomplished, Your Running JVMXRay!  You should see queued messages scroll over your console window.**

---

# Spring Boot v2.2.0.RELEASE, Spring v5.2.0.RELEASE
Tried testing WebGoat with SprintBoot and couldn't get it to work.  Looks like a SpringBoot problem using security manager but waiting on the team.  A ticket was opened that captures the details.

[SpringBoot Error With SecurityManager and AllPermission #24550](https://github.com/spring-projects/spring-framework/issues/24550)