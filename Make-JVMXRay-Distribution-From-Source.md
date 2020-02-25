Following are the steps to produce the distribution from source.  You will need git and Maven tools on your system.

1) Create a jvmxray folder
2) CD to the jvmxray folder
3) git clone https://github.com/spoofzu/jvmxray.git
4) mvn package
5) CD to target

The target directory contains two jars.  One contains all dependencies the older does not.  For most application servers you can use the jar with no dependencies.
