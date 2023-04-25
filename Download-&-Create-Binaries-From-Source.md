Building from source is easy.  Following are the steps to produce the distribution from source.
1) CD to your github folder or wherever you have your open source projects stored.
>       cd ~/github/
2) Clone the JVMXRay repro
>       git clone https://github.com/spoofzu/jvmxray.git
3) CD to the new jvmxray project folder. You should see the jvmxray folder in the current directory.
>       cd jvmxray/
4) Build the JVMXRay project.
>       mvn clean install
5) Update the target's framework logging configuration (e.g., log4j2.xml, logback.xml, etc).  You will need to update the target logging configuration to log the new JVMXRay security events per your requirements.  Take a look at JVMXRay's sample agent logging configuration to get some ideas how to improve your own servers logging config to handle security events according to your requirements, [logback.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/src/main/resources/logback.xml).

5) Inject payload into the target (usually web server).
>       # If JVMXRay dependencies in the classpath...
>       java org.jvmxray.agent.driver.jvmxrayinjector -pid=12345 --agentbasepath=/Users/milton/jvmxray-agent/ --agentpayload=/Users/milton/github/jvmxray/jvmxray-agent/target/jvmxray-agent-0.0.1-jar-with-dependencies.jar
>
>       # Open up the debug UI to manually inject (for experimenting/debugging)
>       java org.jvmxray.agent.driver.jvmxrayinjector --debugui --agentbasepath=/Users/milton/jvmxray-agent/ --agentpayload=/Users/milton/github/jvmxray/jvmxray-agent/target/jvmxray-agent-0.0.1-jar-with-dependencies.jar

**Special notes on JVMXRay dependencies**
The dependencies you decide to include in the target payload to inject depend upon your requirements and the target your monitoring. What does that mean?  If your server is already logging with a framework like logback or log4j2 your then those dependencies are already in your server's classpath.  You can reduce the dependencies you include the in the jvmxray-agent-0.0.1-jar-with-dependencies.jar to the SLF4J APIs only.  In this case, JVMXRay will log using your servers target logging platform and log configuration.  Don't forget to the update your servers log configuration to handle the JVMXRay namespaces and handle security events according to your requirements.  To get some ideas see the following, [logback.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/src/main/resources/logback.xml).

**Congratulations!**

Ok, now you have built JVMXRay binaries but how do you demonstrate it's working?

Next, let's try some quick unit tests.
[Understanding Unit Tests](https://github.com/spoofzu/jvmxray/wiki/Running-&-Understanding-Unit-Tests)