Following are the steps to produce the distribution from source.  You will need git and Maven tools on your system.
1) CD to your github folder or wherever you have your open source projects stored.
<pre>
cd ~/github/
</pre>
<br/>
2) Clone the JVMXRay repro
<pre>
git clone https://github.com/spoofzu/jvmxray.git
<pre/>
<br/>
3) CD to the new jvmxray project folder.  After the clone you should see the jvmxray folder in the current directory.
<pre>
cd jvmxray/
</pre>
<br/>
4) Build the JVMXRay project.
<pre>
mvn package
</pre>
<br/>
5) CD to target.  After the project is built, grab the jar binaries.
<pre>
cd target/
</pre>
<br/>
One contains all JVMXRay dependencies the other does not.  Grab the one appropriate for your project.