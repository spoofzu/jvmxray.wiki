Following are the steps to produce the distribution from source.  You will need git and Maven tools on your system.
```
1) CD to your github folder.  Wherever you have your open source projects stored.
2) Type, git clone https://github.com/spoofzu/jvmxray.git
3) CD to the new jvmxray project folder
4) Type, mvn package
5) CD to target
```
The jvmxray\target directory contains two jars.  One contains all JVMXRay dependencies the other does not.  If your using JVMXRay on an application server like Tomcat, try the jar without dependencies first, JVMXRay-0.0.1-SNAPSHOT.jar.
