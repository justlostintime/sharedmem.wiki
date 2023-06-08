
## Sharedmem Static Implementation Version 3.18.2

SharedMem and MEM are implemented as Static classes with  static functions.
 
### SharedMem 

SharedMem is the high level interface to shared application memory blocks allowing a native interface to Gambas Native data Types, Object etc stored and shared by the shared memory block. This interface manages the available memory and allocated blocks for variables, Memory is placed back into the memory pool as it is freed by changing the type of a variable or directly by freeing the variable programatically. Variables are allocated a Symbol Table, header and a data portion when created.

### MEM

MEM is the lowest level interface to the raw shared memory area. MEM uses a virtual memory model allowing the relocation and loading of memory segments at runtime. It stores a Gambas variable value into the memory area where ever the provided virtual address points. MEM also Handles the translation from 0 base offsets(Virtual Address) from start of the shared memory segment used by the program to the real memory address. MEM also sets the variable type as a leading byte before the data is stored. 

Virtual memory address refers to the offset in the allocated shared memory block. This was used so shared memory area could be remapped or mapped to different locations in an applications address space.

If a type is not provided by a program MEM will use the type of the values passed when storing data.

### Interface Definition

#### Configuration
All file save and load operations take place in the directory of the user starting the application and by default the ~/vars sub directory.
SharedMem always creates two memory segments one contains the Variable symbol table the other contains the he Variable data.
the symbol table currently has a limit of 1.5 meg divided by the size of a symbol table entry. Approx 5900 entries.

#### Begin()
```
Static Public Sub Begin(Optional blockSize As Variant = ".") As Boolean 
```
Programmers reserve a section of shared memory for the application by calling ShareMem.Begin

BlockSize can be any size supported by local os. This Function cause a section of memory to be mapped to the current application using the mmap system call. This un-named section of mapped memory may only be accessed by The Main program and Tasks started by the main program.

If Blocksize is "." or a filename then begin will attempt to locate the filename.mem file or if the "." then it looks for a file named DefaultSaveLocation & Application.Name & ".mem". If this file is found then it us used a the prototype for the shared memory size and contents. When a ZFilename or "." is specified all variables contained in the file are restored. This is normally created by the End() function.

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
Unlike the Begin function, this can not load an image into memory, The program must call the merge function with the .mem file to be merged into the shared memory. This is done to allow different application to load a private dataset as needed into the shared region of memory.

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
If a filename is provided then all Variables will be stored to a file with filename and an appended ".mem". This can be reloaded after a begin to recover the last state of the shared memory segment. A "." may be used causing the file to be created using the default name and location.

#### ClearMem()
```
    Static Public Sub ClearMem()
```
When called this function will release all allocated variables and clear the symbol table for all active applications or tasks referring to this shared memory segment.

#### DumpMem()
```
    Static Public Sub DumpMem(mPointer As Pointer, IntLength As Integer, Optional Filename As String = User.home & "/Desktop/dumpfile.ghex")
````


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
  
  Only single dimension arrays are supported
  
  Sample program
  
  
  
  
  
  
	
	
