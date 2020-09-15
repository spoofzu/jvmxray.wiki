Following are the steps to produce the distribution from source.  You will need git and Maven tools on your system.
1) CD to your github folder or wherever you have your open source projects stored.
<code>
cd ~/github/
</code><br/>
2) Clone the JVMXRay repro
<code>
git clone https://github.com/spoofzu/jvmxray.git
<code/>
3) CD to the new jvmxray project folder.  After the clone you should see the jvmxray folder in the current directory.
<code>
cd jvmxray/
</code>
4) Build the JVMXRay project.
<code>
mvn package
</code>
5) CD to target.  After the project is built, grab the jar binaries.
<code>
cd target/
</code>
One contains all JVMXRay dependencies the other does not.  Grab the one appropriate for your project.