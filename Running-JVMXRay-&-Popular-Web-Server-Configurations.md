
Following are general instructions to run JVMXRay under any Java application or Java application server.<br/>
1) Get JVMXray code.  First build JVMXRay from source (or download the binary), [details](https://github.com/spoofzu/jvmxray/wiki/Download-&-Create-Binaries-From-Source).<br/>
2) CD to the JVMXRay project root (e.g., ~/github/jvmxray).<br/>
>      cd ~/github/jvmxray
3) Copy JVMXRay jar to the web application server classpath (or edit classpath to find jar). The project source as configured offers two options, 
JVMXRay code without dependencies, 'jvmxray-agent-0.0.1.jar'.
JVMXRay code with dependencies, 'jvmxray-agent-0.0.1-jar-with-dependencies.jar'
Keep in mind when injecting the agent into another process that the target process needs all the correct dependencies to run the agent, and the security manager payload, you inject.  So if you want to run log4j2; for example, you will need to change the agent project maven includes and remove the logback files, add your log4j2 files, the slf4j bindings for log4j2, and rebuild the jars.<br/>
4) Run the injector tool from intellij or the cli in the usual way.  Following is an example command line configuration.
>      java org.jvmxray.agent.driver.jvmxrayinjector -pid=345 -agentpayload=/Users/milton/github/jvmxray/jvmxray-agent/target/jvmxray-agent-0.0.1-jar-with-dependencies.jar -agentLoggingFramework=logback
Following are the command line settings from the injector tool.
```
usage: jvmxrayinjector
 -ap,--agentpayload <JAR FILE>                JAR FILE is the agent
                                              payload to inject for
                                              jvmxray monitoring.
 -du,--debugui                                The debug UI is useful for
                                              initial setup and tool
                                              development in Integrated
                                              Development Environments.
 -f,--pidfile <PID FILE>                      PID FILE specifies the fully
                                              qualified file name
                                              containing a target PID to
                                              inject jvmxray monitoring.
 -h,--help <COMMAND>                          Specifies the list of the
                                              available commands or type
                                              'help COMMAND' for detailed
                                              information.
 -i,--pid <PID VALUE>                         PID VALUE specifies target
                                              process id to inject jvmxray
                                              monitoring.
 -l,--agentLoggingFramework <LOG FRAMEWORK>   LOG FRAMEWORK is the agent
                                              logging framework selection
                                              for jvmxray event logging.
                                              The options are 'log4j2' or
                                              'logback'.  The default is
                                              logback.
```
The tool is designed to run in headless configuration for compatibility with scripted installs.  However, the tool also includes a desktop GUI interface for hands-on debug/configuration sessions.  The debug option enables the UI.  The tool shows injectable targets for testing sessions.

**Mission Accomplished, Your Running JVMXRay!**