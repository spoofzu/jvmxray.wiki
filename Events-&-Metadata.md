Following is a summary of events you can capture from JVMXRay.  The events are issued from the JVM for access requests to protected resources.  Specifics about the events and metadata are provided by Oracle and specifications.


```
INFORMATION:
Please keep in mind, while this page describes project 
architecture related to events and event metadata,

THIRD PARTY CLIENT/SERVER CONFIGURATION ARE NOT CURRENTLY
SUPPORTED.  JVMXRAY AGENTS ARE DESIGNED TO COMMUNICATE
ONLY TO JVMXRAY SERVERS.  LIKEWISE, JVMXRAY SERVERS ARE
ONLY DESIGNED TO COMMUNICATE WITH JVMXRAY CLIENTS.

The intention is not to slow progress for implementors
but instead keep communications focused on the project.
```

# Anatomy of a JVMXRay Event
The internal representation of an event is the org.owasp.jvmxray.event.iEvent.  Events are represented in JSON when sent to the server.  Events, around 30 different types, are supported like the following JSON example.
>       {"ievent": { 
>          "cl": "org.owasp.jvmxray.event.SocketPackageDefineDAO",
>          "st": "-1",
>          "ts": "1600458702416",
>          "td": "main-1",
>          "et": "PACKAGE_DEFINE",
>          "id": "3a62e1c1c91670b2-71d27040-1739cc455a5-8000",
>          "ca": "disabled",
>          "p1": "dummypackagedefinition.jar",
>          "p2": "",
>          "p3": ""
>       }}

| FIELD                | DESCRIPTION                                                        |
| :-------------             | :------------------------------------------------------------------- |
| cl           | Class name.  Implementation class for event. |
| st            | State.  Reserved for future use. -1 assigned by default.  |
| ts   | Timestamp.  Timestamp on the client when event was fired. |
| td   | Thread.  Thread that fired the event. |
| et  | [org.owasp.jvmxray.event.iEvent](https://github.com/spoofzu/jvmxray/blob/master/src/org/owasp/jvmxray/event/IEvent.java) enumeration name, short name of the event type.  One of the following: ACCESS_SECURITY, ACCESS_THREAD, ACCESS_THREADGROUP, CLASSLOADER_CREATE, EXIT, FACTORY, FILE_DELETE, FILE_EXECUTE, FILE_READ, FILE_READ_WITH_CONTEXT, FILE_READ_WITH_FILEDESCRIPTOR, FILE_WRITE, FILE_WRITE_WITH_FILEDESCRIPTOR, LINK, PACKAGE_ACCESS, PACKAGE_DEFINE, PERMISSION, PERMISSION_WITH_CONTEXT, PRINT, PROPERTIES_ANY, PROPERTIES_NAMED, SOCKET_ACCEPT, SOCKET_CONNECT, SOCKET_CONNECT_WITH_CONTEXT, SOCKET_LISTEN, SOCKET_MULTICAST, SOCKET_MULTICAST_WITH_TTL. |
| ca | Stacktrace.  Optional, stacktrace data if assigned. |
| p1 | Parameter 1.  Optional parameter.  Type depends upon event. |
| p2 | Parameter 2.  Optional parameter.  Type depends upon event. |
| p3 | Parameter 3.  Optional parameter.  Type depends upon event. |

***IMPORTANT: All JSON fields (cl, st, ts, etc) are present, even if unassigned.  All data is UTF-8 encoded unless otherwise stated.***

# Supported JVMXRay End-Points

| END-POINT                | DESCRIPTION                                                        |
| :-------------             | :------------------------------------------------------------------- |
| /api/status/           | Supported methods: GET, POST.  Returns an HTML page suitable for display in a web browser.  Intended as a support tool to assess JVMXRay loading on the server.  No additional parameters supported.  Example: https://localhost:9123/api/status/ |
| /api/event/           | Supported methods: GET, POST.  Log an event.  No additional parameters supported.  Example: https://localhost:9123/api/event/ |
| /api/echo/           | Supported methods: GET, POST.  Functionally equivalent to /api/event/ with two exceptions, 1) echoes the received event received in the response, 2) includes a time in milliseconds representing the elapsed time from event creation to when the event was received by the server.  The end-point is used along with /api/status/ to assess performance.  No additional parameters supported.  Example: https://localhost:9123/api/status/ |
| /api/logon/           | (FUTURE) Supported methods: GET, POST.  Authenticate client to server. |
| /api/logoff/           | (FUTURE) Supported methods: GET, POST.  Logoff and release session. |
| /api/config/           | Supported methods: GET, POST.  Return [jvmxray.properties](https://github.com/spoofzu/jvmxray/blob/master/src/jvmxray.properties) configuration to client.  Note Feb 10, 2021, In the near future per agent configuration is supported.  Per agent configuration is useful when you want Production agents to have different configuration then agents on back office systems, etc.  |

***IMPORTANT: At the moment, all end-points are unauthenticated.  This will be improved in the future.  All data is UTF-8 encoded unless otherwise stated.***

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
