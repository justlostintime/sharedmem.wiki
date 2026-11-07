
## Sharedmem Static Implementation Version 3.24.15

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
The symbol table area defaults to 1.5 meg (CollectMemLen, set it before Begin or BeginNamed). It holds two copies of the
table: a change is written into the copy not in use and then made current in one step, so a process that dies while
it saves the table never leaves it half written. Each copy has half the area, approx 2900 entries with the default size.

#### Begin()
```
Static Public Sub Begin(Optional blockSize As Variant = ".") As Boolean 
```
Programmers reserve a section of shared memory for the application by calling ShareMem.Begin

BlockSize can be any size supported by local os. This Function cause a section of memory to be mapped to the current application using the mmap system call. This un-named section of mapped memory may only be accessed by The Main program and Tasks started by the main program.

##### Memory that grows

When its variables use up the memory, Begin() memory grows by BlockSize, as many times as needed. The memory is an
unnamed memfd file mapped shared, so Tasks forked by the program share it: growing extends the file, then the
mapping (mremap). Before version 3.24.15 it was an anonymous shared mapping, which can not grow: writing past its
first size failed with "Illegal memory access".
```
SharedMem.Begin(20000)                      ' 20000 bytes to start with
For i = 1 To 1001
  SharedMem["Var" & CStr(i)] = i            ' the memory grows when it is full
Next
Print SharedMem.Count                       ' 1003: the 1001 variables, #newvar and notifylist
SharedMem.End()
```
Growing may move the memory to another address. Variables use offsets, so they are not affected, but a real address
taken before, with RealAddress() or PhysicalAddress(), is not valid after the memory grew. Get it again right before using it.

A Task forked before the memory grew still has the old, smaller mapping, it can not use the new part. When Tasks share
the memory, start Begin() with a BlockSize large enough before forking them.

If Blocksize is "." or a filename then begin will attempt to locate the filename.mem file or if the "." then it looks for a file named DefaultSaveLocation & Application.Name & ".mem". If this file is found then it us used a the prototype for the shared memory size and contents. When a ZFilename or "." is specified all variables contained in the file are restored. This is normally created by the End() function.

##### Default Save Location
```
Static Public DefaultSaveLocation As String = User.Home & "/vars/" ' the default location for creating stored variables or mem
```
This variable must be set before the first call to a begin or end function if the application wants to specify a different location.

#### BeginNamed()

```
Static Public Sub BeginNamed(Optional MemName As String = User.Name & "gsh", BlockSize As Integer = 4512000, forceCleanup As Boolean = False, ImageFile As String = "") As Boolean
Static Public CreatedSegment As Boolean                ' True when the last BeginNamed created the segment
```
This function will create a Named memory segment which may be accessed by any process or task with the correct user or group permissions.
The creation permissions are octal 660.

Filename defaults to User.name& "gsh" if no name is provided.

Allocation of the segment is the same as the previous begin function.
ImageFile is the image to load when this process creates the segment. It is merged before any other process
can open the segment: the others wait until it is loaded, then use the segment as it is, they do not load it again.
Leave it empty to start with an empty segment, or call Merge() later to load a private dataset into it.
Deciding from outside whether to load the image, for example by checking for the /dev/shm file, races with the
last process ending: the new one can skip the image and get a new empty segment.
```
SharedMem.BeginNamed("myapp", 4512000, False, "myapp.mem")   ' the first process loads ~/vars/myapp.mem
Print SharedMem.CreatedSegment                               ' True in the process that created the segment
Print SharedMem["greeting"]                                  ' a variable from the image, in every process
```

Two files are created in /dev/shm:
 *   FileNameCol  which contains the variable symbol table
 *   FileName     Which contains the variable data this defaults to 4.5 meg


A segment made by an older version of the library, with an other format, is refused with the error
"Memory Database Signature is invalid Expected:3192 Got:3191 ...". End the programs using it, or remove it
(forceCleanup = True, gsh -C for gsh).

##### Note:

A named segment does not grow. When its variables use it up, the assignment raises
"SharedMem is full, the named shared memory ... has n bytes, start it with a larger size". Start it with
a larger BlockSize. Memory made with Begin() grows, see Memory that grows.

##### Locks and processes that end

Every change takes a lock in the shared memory. The locks are robust process shared mutexes: when a process
is killed while it holds one, the next process to lock takes it over (it prints "SharedMem: a process ended
while it held the lock, recovered in ...") and reloads the symbol table. A process waits up to 30 seconds
for a live holder, then the call raises "Race condition sharedmem.name, another process held the lock for 30 seconds".

A process that finds the lock taken retries it briefly before it sleeps: a holder keeps it a few
microseconds, retrying is faster than sleeping and being woken up.

Every process using a named segment holds a shared file lock on it. The last one to call End(), or to end,
removes the two /dev/shm files. A process that crashes is no longer counted.

#### Storage and speed

A string or object is kept in a storage block of a multiple of 1024 bytes. A new value that fits the block is written in
place: only the shared memory changes, the other processes read the value from there and keep their copy of the
symbol table. A value that grows past its block gets a new block, and the symbol table is saved, as it is when a
variable is created, freed or renamed. Each saved table makes every other process reload the whole table at its next
access, so many processes creating and freeing many variables at the same time is slow; rewriting variables is fast.
Len() reads the current length from the shared memory.

#### Errors

Assigning a variable, SharedMem["MyVariable"] = value, raises the error when the value can not be stored,
for example when the memory is full. Reading a variable that does not exist prints
"Sharedmem._get error: Symbol not found 'name'" and returns Null.

#### End()
```
    Static Public Sub End(Optional FileName As String = "\t\t")
```
When the program is closing or ending the programmer will call the SharedMem.end() function to release all mmapped memory segments.
If a filename is provided then all Variables are stored to that file, in DefaultSaveLocation when it has no
directory. This can be reloaded with Merge(), or with BeginNamed(..., ImageFile), to recover the last state of the
shared memory segment. A "." may be used causing the file to be created using the default name and location,
DefaultSaveLocation & Application.Name & ".mem".

The image holds every variable of the segment, also the ones other processes made, and is written while holding the
lock, so no process changes a variable meanwhile. It is written to file.tmp.pid and renamed over the file: a process
reading the image, or another saving it at the same time, never sees a half written file.

#### Sync() and Restore()
```
    Static Public Sub Sync(Optional Symbol As String = ".", filename As String = ".") As Boolean
    Static Public Sub Restore(Optional Symbol As String = "", filename As String = "") As Boolean
```
Sync(".", filename) saves all the variables, as End does, without ending. Restore(".", filename) ends and begins
again from the image. With a Symbol name they write or read that one variable (WriteVarTo, ReadVarFrom).
The filename: a name is used and remembered, "." is the default Application.mem, "" is the last file used.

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
	
	The function name defaults to MyVariable_changed(Value As Variant, Name As String). this may be over ridden by an explicit function passed at creation of notify
	The function gets the new value and the variable name, for a private variable the plain name ("path", not "path@tag").

	The notify function is called by the Gambas event loop, as an event: as soon as another process changes the variable,
	while the program is in a Wait or back in the event loop. Each waiting process has a pipe,
	/dev/shm/sharedmem-notify-pid, that the changing process writes a byte to; the program watches it. Nothing runs inside
	a signal handler. A program that is busy and not in the event loop gets the call at its next SharedMem read, write
	or Exist, or when it calls SharedMem.CheckNotify(). The pipe is removed by End, or by the next change when the process
	was killed. A process of a version before 3.24.9 gets signal 16 instead.
```
' a class Watcher with:
'   Public Sub counter_changed(Value As Variant, Name As String)
'     Print Name; " is now "; Value
'   End

SharedMem.BeginNamed("myapp")
SharedMem["counter"] = 0
Dim w As New Watcher
SharedMem.NotifyChange("counter", w, -1)        ' calls w.counter_changed on every change
For i As Integer = 1 To 300
  Wait 0.01                                     ' the event loop calls counter_changed as soon as another process changes counter
Next
SharedMem.NotifyCancel("counter", w)
SharedMem.End()
```
	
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


#### Private variables

A private name gives each process tree its own copy of a variable: the process that sets the tag, and every
program it starts, see one copy, another tree has its own. gsh uses it for $path and the variables given to setsync.
```
Static Public Sub SetPrivate(Names As String[], Tag As String)   ' Names are private under Tag, an empty Tag turns it off
Static Public Sub AddPrivate(Name As String)                     ' one more private name for this tree
Static Public PrivateTag As String                               ' the tag of this tree, "" when none
Static Public Sub PrivateName(Symbol As String) As String        ' the stored name: name@tag for a private name
Static Public Sub PlainName(sName As String) As String           ' name@tag of this tree back to name
Static Public Sub FreePrivate()                                  ' free this tree's copies, when the tag owner ends
Static Public Sub FreeStalePrivate()                             ' free the copies of trees whose tag pid is gone
```
A private copy is stored as name@tag. Every call that takes a variable name maps it, so the program uses the
plain name. Variables() and For Each show this tree's copy under the plain name and hide the copies of other trees.
The tag and the names are exported in the environment (SHAREDMEM_PRIVATE_TAG, SHAREDMEM_PRIVATE): a program
started from the process picks them up when it loads the library. Each tree records its names in the
variable #private@tag, so FreePrivate also frees names a child added.
```
SharedMem.BeginNamed("myapp")
SharedMem["path"] = "/usr/bin"                          ' the shared value
SharedMem.SetPrivate(["path"], CStr(Application.Id))    ' path is now private to this process and its children
SharedMem["path"] = "/opt/a"                            ' stored as path@pid, the shared value is unchanged
Print SharedMem["path"]                                 ' prints /opt/a
Print SharedMem.Variables("pa*").Join(",")              ' prints path
SharedMem.FreePrivate()                                 ' before End
SharedMem.End()
```

#### Environment backed variables

An env backed name is the environment variable of each process, nothing is stored in the shared memory.
gsh uses it for $pwd.
```
Static Public Sub SetEnvBacked(Name As String, EnvName As String)
Static Public Sub IsEnvBacked(Name As String) As Boolean
```
Reading the name returns Env[EnvName]. Writing it sets Env[EnvName]. For PWD a write also checks the
directory, changes to it and sets OLDPWD, a relative directory is taken from the current one. The list is
exported in the environment (SHAREDMEM_ENVVARS), programs started from the process use it too.
```
SharedMem.SetEnvBacked("pwd", "PWD")
Print SharedMem["pwd"]          ' the directory of this process
SharedMem["pwd"] = "/tmp"       ' changes the directory of this process
Print Env["PWD"]                ' prints /tmp
```
