Building from source is easy.  Following are the steps to produce the distribution from source.
1) CD to your github folder or wherever you have your open source projects stored.
>       cd ~/github/
2) Clone the JVMXRay repro
>       git clone https://github.com/spoofzu/jvmxray.git
3) CD to the new jvmxray project folder.  After the clone you should see the jvmxray folder in the current directory.
>       cd jvmxray/
4) Build the JVMXRay project.
>       mvn clean install
5) CD to jvmxray-agent/target.  After the project is built, grab the jar binaries.  When complete, one directly contains all JVMXRay dependencies the other does not.  Grab the one appropriate jar file for your application.
>       cd target/
>       cp jvmxray-agent-0.0.1.jar {destination to your app server jar/class path}
6) Log framework dependencies.  JVMXRay uses the slf4j logging facade.  You configuration determines the specifics.  Generally, you will include your desired slf4j logging implementation and bindings files.  You can include these in the target system to be monitored classpath or you may include them as dependencies in jvmxray-agent pom.xml.  The pom.xml includes slf4j, logback, and logbacks slf4j binding dependencies and a jar with the dependencies is available at ../target/jvmxray-agent-0.0.1-jar-with-dependencies.jar upon completion of the build.

**Congratulations!**

Ok, now you have built JVMXRay binaries but how do you demonstrate it's working?

Next, let's try some quick unit tests.
[Understanding Unit Tests](https://github.com/spoofzu/jvmxray/wiki/Running-&-Understanding-Unit-Tests)