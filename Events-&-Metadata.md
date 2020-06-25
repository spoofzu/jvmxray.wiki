Following is a summary of events you can capture from JVMXRay.  The events are issued from the JVM for access requests to protected resources.  Specifics about the events and metadata are provided by Oracle and specifications.

# Anatomy of a JVMXRay Event
```
2020-03-21 06:12:16 UTC 619 1 FILE_READ checkRead(String),/Users/milton/Tomcat/apache@tomcat@9.0.31/conf/context.xml 
```
| FIELD                | DESCRIPTION                                                        |
| :-------------             | :------------------------------------------------------------------- |
| DATE/TIME in UTC           | Timestamp event was generate when it was fired on server. |
| EVENT COUNT            | Optional, Number of times the event was fired. This field is only provided by aggregation adaptor. |
| APPLICATION IDENTITY   | Unique identity assigned to the application instance that fired the event. |
| EVENT TYPE   | Event type fired as provided in JVMXRay Events table, ACCESS_SECURITY, ACCESS_THREAD, etc. |
| METHOD SIGNATURE  | Overloaded method signature of [java.lang.SecurityManager](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html) called when method was fired.
| MEMO | The contents of this field depended upon event type and described by the following table, JVMXRay Event Metadata. |

The appearance and format of the field data is dependent upon the choice of configuration and adaptor you use.

# Important Related JVM Resources
[Permissions in the JDK](https://docs.oracle.com/javase/8/docs/technotes/guides/security/permissions.html), technical documentation for JVM permissions.

[java.lang.SecurityManager](https://docs.oracle.com/en/java/javase/12/docs/api/java.base/java/lang/SecurityManager.html), This is the base class for NullSecurityManager and all security manager implementations.

[Default Policy Implementation and Policy File Syntax](https://docs.oracle.com/javase/8/docs/technotes/guides/security/PolicyFiles.html), provided as a reference but policy enforcement is not supported in the NullSecurityManager.

# JVMXRay Event Types
| EVENT TYPE                | DESCRIPTION                                                        |
| :-------------             | :------------------------------------------------------------------- |
| ACCESS_SECURITY           | Event fired when permission with the specified permission target name should be granted or denied. |
| ACCESS_THREAD             | Event fired when calling thread attempts to modify thread argument.  |
| ACCESS_THREADGROUP        | Event fired when calling thread attempts to modify the thread group argument. |
| ACCESS_SECURITY           | Event fired when permission with the specified permission target name should be granted or denied. | 
| ACCESS_THREAD     	    |  Event fired when calling thread attempts to modify thread argument.| 
| ACCESS_THREADGROUP 	    | Event fired when calling thread attempts to modify the thread group argument.| 
| CLASSLOADER_CREATE 	    | Event fired upon creation of a new class loader.| 
| EXIT               	    |  Event fired upon request to halt Java Virtual Machine with specified status code.| 
| FACTORY                   | Event fired upon requests to set the socket factory used by ServerSocket or Socket, or the stream handler factory used by URL.| 
| FILE_DELETE      	    | Event fired upon request to delete specified file.| 
| FILE_EXECUTE      	    | Event fired upon request to execute specified subprocesses. | 
| FILE_READ  	     	    | Event fired upon request to read a specified file.| 
| FILE_READ_WITH_CONTEXT    | Event fired upon request to read a specified file within a security context. | 
| FILE_READ_WITH_FILEDESCRIPTOR	 | Event fired upon request to read from a file descriptor.| 
| FILE_WRITE  	      		 | Event fired upon request to write a specified file.| 
| FILE_WRITE_WITH_FILEDESCRIPTOR | Event fired upon request to write to a file descriptor. | 
| LINK               		 | Event fired upon request to dynamically link a specified library.| 
| PACKAGE_ACCESS     		 | Event fired upon request to access a package.  | 
| PACKAGE_DEFINE     		 | Event fired upon request to define classes in the specified package.| 
| PERMISSION         		 | Event fired upon request to privileged resource request.| 
| PERMISSION_WITH_CONTEXT	 | Event fired upon request to privileged resource request within a security  context.| 
| PRINT              		 | Event fired upon request to initiate a print job. | 
| PROPERTIES_ANY     		 | Event fired upon request to access System Properties. |  
| PROPERTIES_NAMED   		 | Event fired upon request to access named System Property. | 
| SOCKET_ACCEPT      		 | Event fired upon socket accepted state. | 
| SOCKET_CONNECT     		 | Event fired upon socket connected state. | 
| SOCKET_CONNECT_WITH_CONTEXT	 | Event fired upon socket connected state within a security context. | 
| SOCKET_LISTEN      		 | Event fired upon socket listen state. | 
| SOCKET_MULTICAST   		 | Event fired for multi-cast socket (join/leave/send/or receive) events. | 
| SOCKET_MULTICAST_WITH_TTL	 | Event fired for multi-cast socket (join/leave/send/or receive) events will TTL.| 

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
