# TO BE UPDATED APR2025 MILTON

# Anatomy of a logged JVMXRay event
Following are descriptions of common event metadata.  Keep in mind, what is logged and how much detail is controlled by logback logging configuration you define.  You may see more or less information in your events.

PRIMARY COLUMN NAME | DESCRIPTION | EXAMPLE
|----------|----------|----------
TIMESTAMP | ISO8601 timestamp | 2023-04-25T20:18:00.774Z 
THREAD | Java thread id.  Useful when many different threads logging. | main
MDC | Log framework Mapped Diagnostic Context(MDC) key/value pairs.  In this case, record format 0.1 | version=0.1
LOGGER | Logger assigned to namespace.  Used to handle each message type uniquely | org.jvmxray.events.io.filewrite
LEVEL | Log level. JVMXRay is like your apps, lower levels like DEBUG, INFO include more meta (STACKFRM events) where as WARN only log the primary event. | DEBUG
MESSAGE | Primary log framework message.  In the case of JVMXRay the MESSAGE is structured data with key/value pairs. (see next table details) | AID=c2f97677bbccd0c2-6347816e-18d9eb374b8-8000 EID=6f77809c0b5f406f-3ab753c9-18d9eb3976b-7d7f CAT=unit-test P1=%2Fvar%2Ffolders%2Fzb%2Flw89d2ms76x75zfy_8btv4l40000gn%2FT%2Fjansi-2.4.0-5b614d71567410f3-libjansi.jnilib.lck P2= P3= CL=unassigned:org.codehaus.plexus.classworlds.realm.ClassRealm

As mentioned, JVMXRay events are structured messages and includes key/value pairs in the MESSAGE column.  Since JVMXRay is extensible you may see other types of metadata not defined.  The explanation for JVMXRay key/value pairs is the following.

MESSAGE KEY/PAIR | DESCRIPTION | EXAMPLE
|----------|----------|---------- 
EID | Unique event ID | EVENTID=6f77809c0b5f406f-3ab753c9-18d9eb3976b-7d7f
AID | Application ID | AID=c2f97677bbccd0c2-6347816e-18d9eb374b8-8000
CATEGORY | Event classification | CATEGORY=unit-test
P1 | Parameter 1.  Value depends on event type (e.g., logger name).  In case of filewrite P1 is the file name. | P1=%2Fvar%2Ffolders%2Fzb%2Flw89d2ms76x75zfy_8btv4l40000gn%2FT%2Fjansi-2.4.0-5b614d71567410f3-libjansi.jnilib.lck
P2 | Parameter 2. Value depends on event type (e.g., logger name). Unused for filewrite | 
P2 | Parameter 3. Value depends on event type (e.g., logger name). Unused for filewrite |

More information is logged if the log level assigned to the event namespace is TRACE or DEBUG.  For example, setting the log level of the namespace of the filewrite event to TRACE produces additional event metadata.  Consider the following.

```
<logger name="org.jvmxray.events.system.exit" level="DEBUG" additivity="false"/>
```

The additional metadata is logged as additional events that provide much more detail into the event fired.  The format is similar to the primary events but includes additional meta (key/value pairs) in the MESSAGE.  Following a description metadata available at the various log levels.

**LogLevel>=INFO**

If an event is logged, it has this following metadata at a minimum.

| MESSAGE KEY/PAIR | DESCRIPTION                                         | EXAMPLE                                                         |
|------------------|-----------------------------------------------------|-----------------------------------------------------------------|
| AID              | Application ID. Unique for each cloud process monitored. | AID=045db2423ef7485e-40573590-18725e16a5e-8000 |
| EID              | Globally unique event ID                            | EVENTID=926bbb1e485f7e27-4d00bb7b-187ba10dfb4-7ffe |
| CAT              | Event classification                                | CATEGORY=unit-test                                              |
| P1               | Parameter 1, Optional depending on event type.      | P1=abc.txt                                                      |
| P2               | Parameter 2, Optional depending on event type.      | P2=def.txt                                                      |
| P3               | Parameter 3, Optional depending on event type.      | P3=ghi.txt                                                      |


**LogLevel=DEBUG**

If a DEBUG event is logged, it has all the metadata of preceding level and also the following additional metadata.

| MESSAGE KEYPAIR | DESCRIPTION                                                       | EXAMPLE                                                           |
|-----------------|-------------------------------------------------------------------|-------------------------------------------------------------------|
| CL              | Classloader that loaded the class. Format, classloader name:classloader class | CL=unassigned:org.codehaus.plexus.classworlds.realm.ClassRealm |


**LogLevel=TRACE**

If a TRACE event is logged, it has all the metadata of preceding level and also the following additional metadata.  Use this level sparingly since too much stackframe will create a performance problem on the server.  This is an age old problem balancing application logging.

| MESSAGE KEYPAIRS | DESCRIPTION                                                                                             | EXAMPLE             |
|------------------|---------------------------------------------------------------------------------------------------------|---------------------|
| DUMPSTACK        | Java stacktrace data containing the class, location it was loaded, and line number at the time the event was fired. Format, classname.methodname(location[filename:linenumber])--> next... | DUMPSTACK=... |


As mentioned previously, your events may have more or less metadata depending on the features you enabled on your server. 


# JVMXRay Event Types
To better understand the metadata available to each event type refer to the online Java documentation links (included).
| EVENT TYPE                                  | FIRED BY CALL TO                                                                                                                                    | DESCRIPTION                                                                                              |
|---------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|
| org.jvmxray.events.access.target            | [SecurityManager.checkSecurityAccess(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkSecurityAccess(java.lang.String)) | Event fired when permission with the specified permission target name should be granted or denied.      |
| org.jvmxray.events.access.thread            | [SecurityManager.checkAccess(Thread)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkAccess(java.lang.Thread))               | Event fired when calling thread attempts to modify thread argument.                                      |
| org.jvmxray.events.access.threadgroup       | [SecurityManager.checkAccess(ThreadGroup)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkAccess(java.lang.ThreadGroup))     | Event fired when calling thread attempts to modify the thread group argument.                            |
| org.jvmxray.events.classloader.create       | [SecurityManager.checkCreateClassLoader()](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkCreateClassLoader())              | Event fired upon creation of a new class loader.                                                         |
| org.jvmxray.events.system.exit              | [SecurityManager.checkExit(int)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkExit(int))                                  | Event fired upon request to halt Java Virtual Machine with specified status code.                        |
| org.jvmxray.events.system.factory           | [SecurityManager.checkSetFactory()](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkSetFactory())                            | Event fired upon requests to set the socket factory used by ServerSocket or Socket, or the stream handler factory used by URL. |
| org.jvmxray.events.io.filedelete            | [SecurityManager.checkDelete(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkDelete(java.lang.String))               | Event fired upon request to delete specified file.                                                       |
| org.jvmxray.events.system.execute           | [SecurityManager.checkExec(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkExec(java.lang.String))                   | Event fired upon request to execute specified subprocesses.                                              |
| org.jvmxray.events.io.fileread              | [SecurityManager.checkRead(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkRead(java.lang.String))                   | Event fired upon request to read a specified file.                                                       |
| org.jvmxray.events.io.filereadwithcontext   | [SecurityManager.checkRead(String, Object)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkRead(java.lang.String,java.lang.Object)) | Event fired upon request to read a specified file within a security context.                             |
| org.jvmxray.events.io.filereadwithfiledescriptor | [SecurityManager.checkRead(FileDescriptor)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkRead(java.io.FileDescriptor))   | Event fired upon request to read from a file descriptor.                                                 |
| org.jvmxray.events.io.filewrite             | [SecurityManager.checkWrite(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkWrite(java.lang.String))                 | Event fired upon request to write a specified file.                                                      |
| org.jvmxray.events.io.filewritewithfiledescriptor | [SecurityManager.checkWrite(FileDescriptor)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkWrite(java.io.FileDescriptor)) | Event fired upon request to write to a file descriptor.                                                  |
| org.jvmxray.events.system.link              | [SecurityManager.checkLink(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkLink(java.lang.String))                   | Event fired upon request to dynamically link a specified library.                                        |
| org.jvmxray.events.classloader.packageaccess | [SecurityManager.checkPackageAccess(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPackageAccess(java.lang.String)) | Event fired upon request to access a package.                                                            |
| org.jvmxray.events.classloader.packagedefine | [SecurityManager.checkPackageDefinition(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPackageDefinition(java.lang.String)) | Event fired upon request to define classes in the specified package.                                     |
| org.jvmxray.events.permission.check         | [SecurityManager.checkPermission(Permission)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPermission(java.security.Permission)) | Event fired upon request to privileged resource request.                                                |
| org.jvmxray.events.permission.checkwithcontext | [SecurityManager.checkPermission(Permission, Object)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPermission(java.security.Permission,java.lang.Object)) | Event fired upon request to privileged resource request within a security context.                      |
| org.jvmxray.events.system.print             | [SecurityManager.checkPrintJobAccess()](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPrintJobAccess())                     | Event fired upon request to initiate a print job.                                                       |
| org.jvmxray.events.system.propertiesany     | [SecurityManager.checkPropertiesAccess()](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPropertiesAccess())                 | Event fired upon request to access System Properties.                                                    |
| org.jvmxray.events.system.properertiesnamed | [SecurityManager.checkPropertyAccess(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPropertyAccess(java.lang.String)) | Event fired upon request to access named System Property.                                               |
| org.jvmxray.events.socket.accept            | [SecurityManager.checkAccept(String, int)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkAccept(java.lang.String,int))      | Event fired upon socket accepted state.                                                                 |
| org.jvmxray.events.socket.connect           | [SecurityManager.checkConnect(String, int)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkConnect(java.lang.String,int))    | Event fired upon socket connected state.                                                                |
| org.jvmxray.events.socket.connectwithcontext | [SecurityManager.checkConnect(String, int, Object)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkConnect(java.lang.String,int,java.lang.Object)) | Event fired upon socket connected state within a security context.                                      |
| org.jvmxray.events.socket.listen            | [SecurityManager.checkListen(int)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkListen(int))                              | Event fired upon socket listen state.                                                                   |
| org.jvmxray.events.socket.multicast         | [SecurityManager.checkMulticast(InetAddress)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkMulticast(java.net.InetAddress)) | Event fired for multi-cast socket (join/leave/send/or receive) events.                                  |
| org.jvmxray.events.socket.multicastwithttl  | [SecurityManager.checkMulticast(InetAddress, byte)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkMulticast(java.net.InetAddress,byte)) | Event fired for multi-cast socket (join/leave/send/or receive) events with TTL.                         |

# Important Related JVM Resources
The following are additional resources related to core Java features significant to JVMXRay.
[Permissions in the JDK](https://docs.oracle.com/javase/8/docs/technotes/guides/security/permissions.html), technical documentation for JVM permissions.

[java.lang.SecurityManager](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html), This is the base class for NullSecurityManager and all security manager implementations.

[Default Policy Implementation and Policy File Syntax](https://docs.oracle.com/javase/8/docs/technotes/guides/security/PolicyFiles.html), provided as a reference but policy enforcement is not supported by JVMXRay currently.
