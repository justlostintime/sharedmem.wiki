# Gambas Shared Memory Component

## Overview

This component is composed of two separate interface types Classic C like module interface implemented as the Static class SharedMem.
Currently this version is production quality. The second interface is an object oriented implemented by the Class ShmMem currently this interface is in beta but is the fastest and most reliable version.

Both interfaces provide basically the same interface for using shared memory in your application.

Both interfaces allow the user to directly store and retrieve Gambas object, collections, arrays and Native classes directly
through simple notation. Some examples ShmMem.MyVar = 1, ShmMem["MyVar"] = 1,  ShmMem!MyVar = 1. See later sections for practical examples.
The Static Interface uses the same notation : SharedMem.MyVar = 1 .... etc.

There is no requirement to declare a variable before use.

All variables access is fully re-entrant and protected by semaphores. 

All Shared memory variables are dynamic and the type may be changed on the fly with one exception. You may not change the type of a variable for which a task/process has asked to be notified when a change occurs.

This component is available from by installing from the following Private PPA or as source from this repository

### Configuring PPA on Ubuntu 

```
curl -s --compressed "https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu/KEY.gpg" | sudo apt-key add -
sudo curl -s --compressed -o /etc/apt/sources.list.d/gsh.list "https://raw.githubusercontent.com/justlostintime/ppa/main/ubuntu/gsh.list"
sudo apt update
```
## Description

In Short Shared memory is used to transfer data between Tasks/Processes in Gambas without using kernel buffer transfers and copies. Memory is accessed and modified directly by each task. Information is available and shared by all tasks as soon as it is changed. The access to each part of shared memory variables is protected form concurrent changes by semaphore locks. All tasks and objects can request to be notified of changes in real time.
 	
## Sharedmem Static Implementation Version 1

SharedMem and MEM are implemented as Static classes with  static functions.
 
### SharedMem 

SharedMem is the high level interface allowing direct interface to Gambas Native data Types Object etc. This interface manages the available memory and allocated blocks for variables, Memory is placed back into the memory pool as it is freed by changing the type of a variable or directly by freeing the variable programatically. Variables Are allocated a header and a data portion when created.

### MEM

MEM is the lowest level interface to the raw shared memory area. It stores a Gambas variable value into the memory area where ever the provided virtual address points. MEM also Handles the translation from 0 base offsets(Virtual Address) from start of the shared memory segment used by the program to the real memory address. MEM also sets the variable type as a leading byte before the data is stored. 

If a type is not provided by a program MEM will use the type of the values passed when storing data.

### Interface Definition

#### Configuration
All file save and load operations take place in the directory of the user starting the application and sub directory.
SharedMem alway creates to memory segments one contains the Variable symbol table the other contains the he Variable data.
the symbol table currently has a limit of 

#### Begin()
```
Static Public Sub Begin(Optional blockSize As Variant = ".") As Boolean 
```
Programmers reserve a section of shared memory be writing the ShareMem.Begin

BlockSize can be any size supported by local os. This Function cause a section of memory to be mapped to the current application using the mmap system call. This un-named section of mapped memory may only be accessed by The Main program and Tasks started by the main program.

If Blocksize is "." or a filename then begin will attempt to locate the filename.mem file or in the "." then it looks for a file named DefaultSaveLocation & Application.Name & ".mem". If this file is found then it us used a the prototype for the shared memory and the it specifies is used, all variables contained in the file are restored. This is normally created by the End() function.

##### Default Save Location
```
Static Public DefaultSaveLocation As String = User.Home & "/vars/" ' the default location for creating stored variables or mem
```
This variable must be set before the first call to a begin or end function if the application wants to specify a different location.

#### BeginNamed()

```
Static Public Sub BeginNamed(Optional MemName As String = User.Name & "gsh", BlockSize As Integer = 4512000, forceCleanup As Boolean = False) As Boolean
```
This function will create a Named memory segment which may be accessed by any process or task with the correct user or group permissions.
The creation permissions are octal 660.

Filename defaults to User.name& "gsh" if no name is provided.

Allocation of the segment is the same as the previous begin function.
Unlike the Begin function, this can not load an image into memory, The program must call the merge function with the .mem file to be merged into the shared memory.

Two files are created in /dev/shm:
 *   FileNameCol  which contains the variable symbol table
 *   FileName     Which contains the variable data this defaults to 4.5 meg


##### Note:

When the allocated section of Memory is used up by variables then a new Block will be allocated automatically.

#### End()
```
Static Public Sub End(Optional FileName As String = "\t\t")
```
When the program is closing or ending the programmer will call the SharedMem.end() function to release all mmapped memory segments.
If a filename is provided then all Variables will be stored to a file with filename and an appended ".mem". This can be reloaded after a begin to recover the last state of the shared memory segment.

	
	Programmers create shared variables by using SharedMem["MyVariable"] = anything. 

	When variables are created or released all referring tasks are notified of the change and syncronized. 
	
	Upon creation the variable is available to all tasks created by the parent application.
	
	Tasks can request notification of changes to a shared variable by using the SharedMem.NotifyChange("MyVariable",objectRequestingNotify, optional timeout, Method to call)
	
	NotifyChange(Symbol As String, NotifyObject As Object, Optional iTimeOut As Long = 0, FunctionName As String = "") As Boolean
	
	This returns  true if it worked. Timeouts can be -1 = notify of every change forever, 0 = one shot notify of next change, > 0 = one shot notify only before timeout
	
	The function name defaults to MyVariable_changed(value as variant). this may be over ridden by an explicit function passed at creation of notify
	Notify funtion are executed in real time thru a signal 31. So should do as little as possible when called.
	
	The object [passed ] is ussually ME, but can be any object.
	
	Notify can be cancelled for a variable by using the SharedMem.NotifyCancel("MyVariable",objectWaiting).
	NotifyCancel(Symbol As String, NotifyObject As Object)
	
	It should be noted that any number of objects may wait for a change, as well as any number of tasks and task objects. within the Parent and child processes.
	
	Storing and loading variables and using variables
	
	Individual variables may be saved and stored to disk files. The default save location is /home/username/vars/variable
	
	This is dome with the SharedMem.WriteVarTo("MyVar",Optional filename) and SharedMem.ReadVarFrom("MyVar", Optional fileName)
	
	Any Variable may be saved, When loading a variable it is created from the file, if a variable of the same name exists it is deleted and replaced by the new one.
	
  The actual storage location pointer is available for all variables using the SharedMem._varptr("MyVariable")
  
  The length of a variable can be accessed using the SharedMemory._sizeof("MyVariable")
  
  Elements of array variable me be directly accessed and set using the subscript notation only simple datatype and not strings are supported at this time
  To get or set an array element use the following notation
  
  SharedMem["MyArray"] = [1,2,3,4,5,6,7,8,9,0]
  a = SharedMem["MyArray",2]
   a is set to 2
  SharedMem["MyArray",2 ] = 34
  or
  inc SharedMem[MyArray,2]
  
  Only single dimention arrays are supported
  
  Sample program
  
  
  
  
  
  
	
	