# JVMXRay Running On - Any Application Server
Following are general instructions to run JVMXRay under any Java application or Java application server.<br/>
1) Get JVMXray code.  First build JVMXRay from source (or download the binary), [details](https://github.com/spoofzu/jvmxray/wiki/Make-JVMXRay-Distribution-From-Source).<br/>
2) CD to the JVMXRay project root (e.g., ~/github/jvmxray).<br/>
>      cd ~/github/jvmxray
3) Copy JVMXRay jar to application server classpath (or edit classpath to find jar). Try the jar with dependencies first, JVMXRay-0.0.1-jar-with-dependencies.jar.  If your project includes JVMXRay dependencies, include the jar without dependencies.<br/>
4) Turn on the security manager.<br/>
>     -Djava.security.manager=org.owasp.jvmxray.driver.NullSecurityManager
5) Assign JVMXRay properties from URL. Loads configuration from the specified server.  Default is, ./jvmxray.properties which loads the configuration from jar file.<br/>
>     -Djvmxray.configuration=https://host:port/
When started, the server creates an initial unique identity in project root directory in a file, [jvmxrayinstanceid.properties](https://github.com/spoofzu/jvmxray/wiki/Architecture).  Each event is tagged with the unique identity.  JVMXRay will now begin capturing events and sending them to the server as specified in configuration.<br/>

**Mission Accomplished, Your Running JVMXRay!**

# JVMXRay Running On - Tomcat Version 9
Following provides a method to run Tomcat examples with JVMXRay.
1) Download and install Tomcat per their instructions.
2) Create a file in Tomcat's CATALINA_HOME\\bin directory named, setenv.sh.
3) Copy the following to **setenv.sh**.  Identity is a random VMID by default or one you assign, update with any String value of allowable characters [FileUtil.ALLOWED_CHAR](https://github.com/spoofzu/jvmxray/blob/master/src/org/owasp/jvmxray/util/FileUtil.java) to reflect application unique cloud instance identity.  The identity is used to identify each server's events uniquely along with others in the cloud.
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

---

# Spring Boot v2.2.0.RELEASE, Spring v5.2.0.RELEASE
Tried testing WebGoat with SprintBoot and couldn't get it to work.  Looks like a SpringBoot problem using security manager but waiting on the team.  A ticket was opened that captures the details.

[SpringBoot Error With SecurityManager and AllPermission #24550](https://github.com/spring-projects/spring-framework/issues/24550)