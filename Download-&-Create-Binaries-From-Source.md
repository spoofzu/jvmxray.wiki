Building from source is easy.  Following are the steps to produce the distribution from source.
1) CD to your github folder or wherever you have your open source projects stored.
>       cd ~/github/
2) Clone the JVMXRay repro
>       git clone https://github.com/spoofzu/jvmxray.git
3) CD to the new jvmxray project folder. You should see the jvmxray folder in the current directory.
>       cd jvmxray/
4) Build the JVMXRay project.
>       mvn clean install
5) CD to jvmxray-agent/target.  After the project is built, you will notice two jars, one with and one without dependencies.  I've built the project to include the correct set of dependencies for running the tools and demo.  Specific dependencies are expected to vary, depending upon your servers logging framework and the goals for your project.
>       cd target/
>       cp jvmxray-agent-0.0.1.jar {destination to your app server jar/class path}
6) Log framework dependencies.  JVMXRay uses the slf4j logging facade.  Generally, you will include your desired SLF4Jlogging implementation and bindings files.  You can include these in the target system to be monitored classpath or you may include them as dependencies in agent jar via the [pom.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/pom.xml).  The agent projects [pom.xml](https://github.com/spoofzu/jvmxray/blob/master/jvmxray-agent/pom.xml) includes dependencies for, slf4j, log4j2, and logback.  To build logback you need to open the agent pom.xml, comment out the log4j2 dependencies and uncomment the logback dependencies.  In any case, these are not JVMXRay challenges so much as logging challenges getting multiple components play well with each other.

**Congratulations!**

Ok, now you have built JVMXRay binaries but how do you demonstrate it's working?

Next, let's try some quick unit tests.
[Understanding Unit Tests](https://github.com/spoofzu/jvmxray/wiki/Running-&-Understanding-Unit-Tests)