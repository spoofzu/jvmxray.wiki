# Welcome to the JVMXRay wiki!

Following is a summary of events you can capture from JVMXRay.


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
