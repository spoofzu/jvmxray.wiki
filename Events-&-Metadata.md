
Following is a summary of events you can capture from JVMXRay.  The events are issued from the JVM for access requests to protected resources.  Specifics about the events and metadata are provided by referenced Java documentation.

# Anatomy of a logged JVMXRay event
JVMXRay events are two part, 1) the primary event. 2) stacktrace data related to the event.  Consider JVMXRay primary event log message format.

TIMESTAMP | THREAD | MDC | LOGGER | LEVEL | MESSAGE
|----------|----------|----------|----------|----------|----------|
2023-04-25T20:18:00.774Z | main | version=0.1 | org.jvmxray.agent.driver.jvmxraysecuritymanager.events.system.exit | WARN | EVENTTP={EXIT} EVENTID={926bbb1e485f7e27-4d00bb7b-187ba10dfb4-7ffe} AID={045db2423ef7485e-40573590-18725e16a5e-8000} CATEGORY={unit-test} P1={78} P2={} P3={}

Following is a description of the primary event type column names.

PRIMARY COLUMN NAME | DESCRIPTION | EXAMPLE
|----------|----------|----------
TIMESTAMP | ISO8601 timestamp | 2023-04-25T20:18:00.774Z 
THREAD | Java thread id.  Useful when many different threads logging. | main
MDC | Log framework Mapped Diagnostic Context(MDC) key/value pairs.  In this case, record format 0.1 | version=0.1
LOGGER | Logger assigned to namespace.  Used to handle each message type uniquely | org.jvmxray.agent.driver.jvmxraysecuritymanager.events.system.exit
LEVEL | Log level. JVMXRay is like your apps, lower levels like DEBUG, INFO include more meta (STACKFRM events) where as WARN only log the primary event. | WARN
MESSAGE | Primary log framework message.  In the case of JVMXRay the MESSAGE is structured data with key/value pairs. (see next table details) | EVENTTP={EXIT} EVENTID={926bbb1e485f7e27-4d00bb7b-187ba10dfb4-7ffe} AID={045db2423ef7485e-40573590-18725e16a5e-8000} CATEGORY={unit-test} P1={78} P2={} P3={}

As mentioned, JVMXRay events are structured messages and includes key/value pairs in the MESSAGE column.  The explanation for these key/value pairs is the following.

MESSAGE KEY/PAIR | DESCRIPTION | EXAMPLE
|----------|----------|----------
EVENTTP | Event type |  EVENTTP={EXIT} 
EVENTID | Unique event ID | EVENTID={926bbb1e485f7e27-4d00bb7b-187ba10dfb4-7ffe}
AID | Application ID | AID={045db2423ef7485e-40573590-18725e16a5e-8000}
CATEGORY | Event classification | CATEGORY={unit-test}
P1 | Parameter 1.  Value depends on EVENTTP.  In case of EXIT P1 is the exit return code. | P1={78}
P2 | Parameter 2. Value depends on EVENTTP. Unused for EVENTTP={EXIT} | 
P2 | Parameter 3. Value depends on EVENTTP. Unused for EVENTTP={EXIT} |

More information is logged if the log level assigned to the event namespace is INFO or DEBUG.  For example, setting the log level of the namespace of the exit event to DEBUG produces additional event metadata.  Consider the following.

```
<logger name="org.jvmxray.agent.driver.jvmxraysecuritymanager.events.system.exit" level="DEBUG" additivity="false"/>
```

The additional metadata is logged as additional events that provide much more detail into the event fired.  The format is similar to the primary events but includes additional meta (key/value pairs) in the MESSAGE.  Following a description of the subtypes.

MESSAGE KEY/PAIR | DESCRIPTION | EXAMPLE
|----------|----------|----------
STACKFRM | String constant to identity encoded stackframe.  Makes these records easy to identify and search. |  STACKFRM
LVL | Stackframe level.  Frames in the range of 0-N where zero is the first frame.  Note, there is a cap on the number of stackframes captured and currently, 100. | LVL={0}
EVENTTP | Event type |  EVENTTP={EXIT} 
EVENTID | Unique event ID | EVENTID={926bbb1e485f7e27-4d00bb7b-187ba10dfb4-7ffe}
AID | Application ID | AID={045db2423ef7485e-40573590-18725e16a5e-8000}
CATEGORY | Event classification | CATEGORY={unit-test}
CLZ_LDR | Name of the classloader.  It's not always possible to retrieve the classloader name. | CLZ_LDR={primordial}
CLZ_CN | Name of the loaded class. | CLZ_CN={java.lang.Thread} 
CLZ_METHNM | Method name of originating event. | CLZ_METHNM={getStackTrace} 
CLZ_MODNM | Module name | CLZ_MODNM={java.base}
CLZ_MODVR | Module version | CLZ_MODVR={17.0.6} 
CLZ_FILENM | Source of the class. | CLZ_FILENM={Thread.java} 
CLZ_LINENO | Line number of originating event. | CLZ_LINENO={1610}
CLZ_LOCATION | Location of loaded class.  Can be on a file system or URL.  Again, this info is always available. | CLZ_LOCATION={codesource null}
CLZ_NATIVE | Is this method a native method?  Boolean: true or false. | CLZ_NATIVE={false}

# JVMXRay Event Types
| EVENT TYPE           |FIRED BY CALL TO    | DESCRIPTION                                                        |
| :-------------       | :-------    | :------------------------------------------------------------------- |
| ACCESS_SECURITY      | [SecurityManager.checkSecurityAccess(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkSecurityAccess(java.lang.String)) | Event fired when permission with the specified permission target name should be granted or denied. |
| ACCESS_THREAD        | [SecurityManager.checkAccess(Thread)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkAccess(java.lang.Thread)) | Event fired when calling thread attempts to modify thread argument.  |
| ACCESS_THREADGROUP   | [SecurityManager.checkAccess(ThreadGroup)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkAccess(java.lang.ThreadGroup))     | Event fired when calling thread attempts to modify the thread group argument. | 
| CLASSLOADER_CREATE 	| [SecurityManager.checkCreateClassLoader()](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkCreateClassLoader() )    | Event fired upon creation of a new class loader.| 
| EXIT               	| [SecurityManager.checkExit(int)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkExit(int))   |  Event fired upon request to halt Java Virtual Machine with specified status code.| 
| FACTORY               | [SecurityManager.checksetFactory()](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkSetFactory())    | Event fired upon requests to set the socket factory used by ServerSocket or Socket, or the stream handler factory used by URL.| 
| FILE_DELETE      	| [SecurityManager.checkDelete(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkDelete(java.lang.String))   | Event fired upon request to delete specified file.| 
| FILE_EXECUTE      	| [SecurityManager.checkExec(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkExec(java.lang.String))   | Event fired upon request to execute specified subprocesses. | 
| FILE_READ  	     	| [SecurityManager.checkRead(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkRead(java.lang.String))    | Event fired upon request to read a specified file.| 
| FILE_READ_WITH_CONTEXT  | [SecurityManager.checkRead(String,Object)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkRead(java.lang.String,java.lang.Object))   | Event fired upon request to read a specified file within a security context. | 
| FILE_READ_WITH_FILEDESCRIPTOR	 | [SystemManager.checkRead(FileDescriptor)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkRead(java.io.FileDescriptor)) | Event fired upon request to read from a file descriptor.| 
| FILE_WRITE  	      	| [SystemManager.checkWrite(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkWrite(java.lang.String))	 | Event fired upon request to write a specified file.| 
| FILE_WRITE_WITH_FILEDESCRIPTOR  | [SystemManager.checkWrite(FileDescriptor)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkWrite(java.io.FileDescriptor)) | Event fired upon request to write to a file descriptor. | 
| LINK           | [SystemManager.checkLink(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkLink(java.lang.String))    | Event fired upon request to dynamically link a specified library.| 
| PACKAGE_ACCESS    | [SystemManager.checkPackageAccess(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPackageAccess(java.lang.String))	 | Event fired upon request to access a package.  | 
| PACKAGE_DEFINE     	| [SystemManager.checkPackageDefinition(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPackageDefinition(java.lang.String))	 | Event fired upon request to define classes in the specified package.| 
| PERMISSION         	| [SystemManager.checkPermission(Permission)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPermission(java.security.Permission))	 | Event fired upon request to privileged resource request.| 
| PERMISSION_WITH_CONTEXT  | [SystemManager.checkPermission(Permission,Object)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPermission(java.security.Permission,java.lang.Object))	 | Event fired upon request to privileged resource request within a security  context.| 
| PRINT            | [SystemManager.checkPrintJobAccess()](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPrintJobAccess())  		 | Event fired upon request to initiate a print job. | 
| PROPERTIES_ANY     | [SystemManager.checkPropertiesAccess()](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPropertiesAccess())		 | Event fired upon request to access System Properties. |  
| PROPERTIES_NAMED   |	[SystemManager.checkPropertyAccess(String)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkPropertyAccess(java.lang.String))	 | Event fired upon request to access named System Property. | 
| SOCKET_ACCEPT      | [SystemManager.checkAccept(String,int)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkAccept(java.lang.String,int))		 | Event fired upon socket accepted state. | 
| SOCKET_CONNECT     | [SystemManager.checkConnect(String,int)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkConnect(java.lang.String,int))		 | Event fired upon socket connected state. | 
| SOCKET_CONNECT_WITH_CONTEXT	| [SystemManager.checkConnect(String,int,Object)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkConnect(java.lang.String,int,java.lang.Object)) | Event fired upon socket connected state within a security context. | 
| SOCKET_LISTEN      | [SystemManager.checkListen(int)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkListen(int))		 | Event fired upon socket listen state. | 
| SOCKET_MULTICAST   | [SystemManager.checkMulticast(InetAddress)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkMulticast(java.net.InetAddress))		 | Event fired for multi-cast socket (join/leave/send/or receive) events. | 
| SOCKET_MULTICAST_WITH_TTL | [SystemManager.checkMulticast(InetAddress, byte)](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html#checkMulticast(java.net.InetAddress,byte))	 | Event fired for multi-cast socket (join/leave/send/or receive) events will TTL.| 

# JVMXRay Event Metadata
Following is available metadata based upon event type.
| EVENT TYPE                | METADATA DESCRIPTION                                                        |
| :-------------             |:------------------------------------------------------------------- |
| ACCESS_SECURITY   	         | Target Permission Name, Call Stack (if present)| 
| ACCESS_THREAD     		|  Thread Info, Call Stack (if present)| 
| ACCESS_THREADGROUP 		|  ThreadGroup Info, Call Stack (if present)| 
| CLASSLOADER_CREATE 		|  Call Stack (if present) | 
| EXIT               		|  Exit Code, Call Stack (if present) | 
| FACTORY                      	 | Call Stack (if present) | 
| FILE_DELETE      		 | Fully Qualified File Name, Call Stack (if present) | 
| FILE_EXECUTE      		 | Command, Call Stack (if present) | 
| FILE_READ  	     		 | Fully Qualified File Name, Call Stack (if present) | 
| FILE_READ_WITH_CONTEXT           | Fully Qualified File Name, Context Info, Call Stack (if present) | 
| FILE_READ_WITH_FILEDESCRIPTOR	 | File Descriptor Info, Call Stack (if present) | 
| FILE_WRITE  	      		 | Fully Qualified File Name, Call Stack (if present) | 
| FILE_WRITE_WITH_FILEDESCRIPTOR	|  File Descriptor Info, Call Stack (if present) | 
| LINK               		 |  Library Name, Call Stack (if present) | 
| PACKAGE_ACCESS     		 | Package Name, Call Stack (if present)  | 
| PACKAGE_DEFINE     		 | Package Name, Call Stack (if present) | 
| PERMISSION         		 | Permission Name, Permission Actions, Permission Class Name, Call Stack (if  present)| 
| PERMISSION_WITH_CONTEXT	| Permission Name, Permission Actions, Permission Class Name, Context, Call Stack (if present) | 
| PRINT              		 | Call Stack (if present) | 
| PROPERTIES_ANY     		 |  Call Stack (if present) | 
| PROPERTIES_NAMED   		 | Property Name, Call Stack (if present) | 
| SOCKET_ACCEPT      		 | Host Name or IP, Port Number, Call Stack (if present) | 
| SOCKET_CONNECT     		 | Host Name or IP, Port Number, Call Stack (if present) | 
| SOCKET_CONNECT_WITH_CONTEXT	 | Host Name or IP, Port Number, Context, Call Stack (if present) | 
| SOCKET_LISTEN      		 | Port Number, Call Stack (if present) | 
| SOCKET_MULTICAST   		| IP, Call Stack (if present) |     
| SOCKET_MULTICAST_WITH_TTL	 | IP, TTL, Call Stack (if present) | 

# Important Related JVM Resources
The following are additional resources related to core Java features significant to JVMXRay.
[Permissions in the JDK](https://docs.oracle.com/javase/8/docs/technotes/guides/security/permissions.html), technical documentation for JVM permissions.

[java.lang.SecurityManager](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html), This is the base class for NullSecurityManager and all security manager implementations.

[Default Policy Implementation and Policy File Syntax](https://docs.oracle.com/javase/8/docs/technotes/guides/security/PolicyFiles.html), provided as a reference but policy enforcement is not supported in the NullSecurityManager.
