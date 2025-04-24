Building from source is easy.  Following are the steps to produce the distribution from source.
1) CD to your github folder or wherever you have your open source projects stored.
>       cd ~/github/
2) Clone the JVMXRay repro
>       git clone https://github.com/spoofzu/jvmxray.git
3) CD to the new jvmxray project folder. You should see the jvmxray folder in the current directory.
>       cd jvmxray/
4) Build the JVMXRay project.
>       mvn clean install

**Congratulations, you've compiled the JVMXRay source, yay!**

Ok, now you have built JVMXRay binaries but how do you demonstrate it's working?

Next, let's try some quick unit tests.
[Understanding Unit Tests](https://github.com/spoofzu/jvmxray/wiki/Running-&-Understanding-Unit-Tests)