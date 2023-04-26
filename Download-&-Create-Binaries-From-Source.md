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

**Congratulations, you have binaries!**

Ok, now you have built JVMXRay binaries but how do you demonstrate it's working?

Next, let's try some quick unit tests.
[Understanding Unit Tests](https://github.com/spoofzu/jvmxray/wiki/Running-&-Understanding-Unit-Tests)