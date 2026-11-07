
## Sharedmem Static Implementation Version 3.24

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
The symbol table area defaults to 1.5 meg (CollectMemLen, set it before Begin or BeginNamed). The table is shared by
every process using the segment: a hash table of 512 byte slots, one variable in each, approx 2950 variables with the
default size. A variable name has 1 to 127 characters and is not case sensitive. Creating, freeing or renaming a
variable writes only its own slot. A variable appears to the other processes only once its slot is complete, so a
process that dies while it writes one never leaves the table half written.

A segment made by a version before 3.24.14, with the old table, can not be used: Begin and BeginNamed fail with
"Memory Database Signature is invalid". End the programs using it, or remove it (gsh -C for the gsh segment).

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
Print SharedMem.Count                       ' 1004: the 1001 variables, #newvar, #delnotifyq and #notifyq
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
microseconds, retrying is faster than sleeping and being woken up. Reads take the lock too, so a value is never read
half written. A read or a write finds its variable before it takes the lock, and holds the lock only to copy the value.

Every process using a named segment holds a shared file lock on it. The last one to call End(), or to end,
removes the two /dev/shm files. A process that crashes is no longer counted.

#### Storage and speed

A string or object is kept in a storage block of a multiple of 1024 bytes. A new value that fits the block is written in
place: only the value in the shared memory changes. A value that grows past its block gets a new block, and the
variable's slot in the symbol table is rewritten. Len() reads the current length from the shared memory.

How full the memory is: SharedMem.SizeMem, FreeMem and UsedMem, in bytes, 0 outside a session.
```
Print SharedMem.FreeMem; " free of "; SharedMem.SizeMem; ", "; SharedMem.UsedMem; " used"
```

Each process keeps the variables it used in a cache. Finding a cached variable takes no lock: three reads from its slot
tell if it is still the same variable with the same record. Only a variable another process freed, made again or moved
to a new block is read from the table again, and only that one. So many processes creating and freeing variables at
the same time stay fast, and a write never makes the other processes reload anything.

Every read and write takes the one lock of the segment, so processes that access variables all the time share it.
Four processes together do only a little more than one alone, and for strings, which copy their characters while
holding the lock, four processes together do less than one alone. Measured on one machine, values per second
written and read back by each process to its own variable, added up over all processes:

| | 1 process | 4 processes |
|---|---|---|
| Integer | 164,000 | 224,000 |
| String of 15 characters | 97,000 | 58,000 |
| Integer, written by all 4 to one variable | 302,000 | 361,000 |

#### Storing objects

Arrays and Collections are stored as they are. Any other object is stored with Gambas object serialization,
Write As Object, which calls the _write method of its class, and read back by _read. The simplest way to give
a class those methods is to inherit SharedClass:
```
' Gambas class file, MyRecord
Inherits SharedClass

Public Name As String = ""
Public Count As Integer = 0
Public Tags As String[] = []
```
```
Dim r As New MyRecord
r.Name = "first"
r.Count = 3
SharedMem["record"] = r                ' a copy of r is stored
Dim r2 As MyRecord = SharedMem["record"]
Print r2.Name; " "; r2.Count           ' first 3
```
SharedClass saves every public variable and property of the object that is not static, by name, with
Write As Variant: numbers, strings, dates, arrays and Collections, and objects that can be written that way.
Methods and constants are not saved. Reading sets the fields by name and skips a saved field the class does not
have any more, so a class can gain or lose fields between the program that saved and the one that reads.
A class can write its own _write(hFile As File) and _read(hFile As File) instead.

A stored object is a copy: changing r does not change SharedMem["record"], assign it again to store the change.
File and Stream objects can not be stored ("SharedMem Unsupported data type").

Before version 3.24.24 SharedClass saved no fields at all: _write stopped at the first method of the class. An
object stored then, or saved in an image or variable file then, reads back with the default values of its
class. Those files still load, the variables after the object are read correctly.

#### Errors

Assigning a variable, SharedMem["MyVariable"] = value, raises the error when the value can not be stored,
for example when the memory is full. Nothing is lost then: a new variable is not made and leaves no memory in
use, and a variable whose new value of the same type does not fit keeps its old value. A new value of another
type replaces the variable: the old one is freed first, when the new one does not fit the variable is gone. Reading a variable that does not exist prints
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

The image holds every variable of the segment, also the ones other processes made, except the variables whose name
starts with #: those are kept by the library and the programs for the running session, they are never saved to an
image and never loaded from one. It is written while holding the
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
It keeps the variables the notifications use: #newvar, #delnotifyq and #notifyq.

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
	while the program is in a Wait or back in the event loop. Nothing runs inside a signal handler. A program that is
	busy and not in the event loop gets the call at its next SharedMem read, write or Exist, or when it calls
	SharedMem.CheckNotify(). Only a change made after NotifyChange is reported.

	How it works: each waiting process has a queue of events in the shared memory, listed in the variable #notifyq,
	and a pipe, /dev/shm/sharedmem-notify-pid, that it watches. Each variable has in its symbol table slot the list
	of the processes waiting for it: NotifyChange adds the process, NotifyCancel, the end of a one shot wait and End
	take it out, and the list goes with the variable when it is freed. The process changing a variable puts an event
	on the queue of each process in its list, pointing to the variable in the symbol table, and writes the key C into
	their pipes. A new variable gives the event and the key N to the processes in the list of #newvar, the ones that
	called NotifyNew; a freed variable gives the key D to the processes in the list of #delnotifyq, the ones that
	called NotifyDeleted, and its event carries the name, the slot of a freed variable may be used again at once. The waiting process takes its
	events and calls the notify functions of exactly those variables, with their current value. A variable changed
	several times before the process looks gets one call with the last value. A queue holds 1024 events; when it is
	full the oldest is dropped, and after dropped changes the process checks the write time of every variable it
	waits for, so no change is missed. The queue and the pipe are removed by End, or by the next process that starts
	waiting when the process was killed; after that, each variable drops the killed process from its list at its next
	change. The processes that share notifications must all use a version with these queues: the notifylist and
	signal 16 of earlier versions are gone.

	NotifyNew(Object, Optional FunctionName) asks to be told of every variable made by an assignment,
	SharedMem["name"] = value, in any process. The function, newvar_created(Value As Variant, Name As String) by
	default, is called once for each new variable with its value and name. Variables the library makes for itself are
	not reported. NotifyNewCancel(Object) stops it. When more than 1024 events wait in the queue, the oldest new
	variables are not reported and the program prints "SharedMem notify: n new or deleted variables were not reported".

	NotifyDeleted(Object, Optional FunctionName) asks to be told of every variable freed, SharedMem.Free("name"),
	ClearMem, or a Rename that replaces a variable, in any process. The function, var_deleted(Name As String) by
	default, is called once for each one with its name, the plain name for a private variable. Replacing a value of
	another type, Merge and ReadVarFrom free the old variable to make it again at once: that is not reported.
	NotifyDelCanceled(Object) stops it. A deleted event takes 1 to 9 queue entries, by the length of the name.

	A Task is a forked process: when it calls NotifyChange it gets its own pipe, the notify functions of the main program
	and of the Task are called each in their own process. MyTask.Wait() blocks without running the event loop, the main
	program gets no call while it waits there. Wait for the Task with a loop instead:

	    While MyTask.Running
	      Wait 0.05
	    Wend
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
```
' a class NewWatcher with:
'   Public Sub newvar_created(Value As Variant, Name As String)
'     Print "made "; Name; " = "; Value
'   End

SharedMem.BeginNamed("myapp")
Dim nw As New NewWatcher
SharedMem.NotifyNew(nw)                         ' calls nw.newvar_created for each variable made in any process
For i As Integer = 1 To 300
  Wait 0.01
Next
SharedMem.NotifyNewCancel(nw)
SharedMem.End()
```
```
' a class DelWatcher with:
'   Public Sub var_deleted(Name As String)
'     Print Name; " was freed"
'   End

SharedMem.BeginNamed("myapp")
Dim dw As New DelWatcher
SharedMem.NotifyDeleted(dw)                     ' calls dw.var_deleted for each variable freed in any process
For i As Integer = 1 To 300
  Wait 0.01
Next
SharedMem.NotifyDelCanceled(dw)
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

### Reference: the public interface of SharedMem

Every member is static: SharedMem.Begin(), SharedMem["name"] and so on. A name is not case sensitive. For a
private name (SetPrivate) the functions taking a name use this tree's copy. Functions marked internal are public
because other classes of the library use them; a program does not need them.

#### Session

| Member | Description |
|---|---|
| `Begin(Optional BlockSize As Variant = ".") As Boolean` | Unnamed memory, shared with the Tasks forked after it. A number is the size in bytes; the memory grows by that size when it is full. A file name, or "." for DefaultSaveLocation & Application.Name & ".mem", loads that image; when it is missing SymbolTableDefaultLength is used. Raises "Already in Begin-end session" when called twice. |
| `BeginNamed(Optional MemName As String = User.Name & "gsh", MemSize As Integer = 4512000, ForceCleanup As Boolean = False, ImageFile As String = "") As Boolean` | Named memory /dev/shm/MemName and MemNameCol, shared by any process that opens the same name. MemSize is used by the process that creates it, the others map what it made. ForceCleanup removes the files first. ImageFile is merged by the creating process before any other can open the segment. |
| `End(Optional FileName As String)` | Ends the session: cancels this process's notifications, saves an image when FileName is given ("." for the default name), and removes the segment when this was its last process. |
| `isActive() As Boolean` | True between Begin and End. |
| `CreatedSegment As Boolean` | True when this process created the named segment. |
| `BeginError As String` | Why the last Begin failed, for example an invalid memory signature. |
| `Version As String` | The library version, read only. |

#### Variables

| Member | Description |
|---|---|
| `SharedMem["name"]`, `SharedMem["name", index]` | Read or write a variable; the second form reads or writes an element of an array or buffer. Writing a value of another type frees the variable and makes it again, refused while a process waits for it. Reading a missing name prints "Sharedmem._get error: Symbol not found" and returns Null. (_get and _put) |
| `SharedMem.name`, `SharedMem!name` | The same for a name that is a valid identifier. (_unknown and _property) |
| `For Each sName In SharedMem` | The names of the variables, a snapshot taken when the loop starts. (_next) |
| `Exist(Symbol As String) As Boolean` | True when the variable exists. |
| `free(SymbolKey As String, Optional bLock As Boolean = True, bNotify As Boolean = True) As Boolean` | Frees the variable and its storage, False when it does not exist. bLock False: the caller holds the lock. bNotify False: no NotifyDeleted event, for a variable made again at once. |
| `Rename(Symbol As String, NewName As String, Optional Force As Boolean = False)` | Renames a variable. Raises when NewName exists, unless Force: then that variable is freed first. The waits on the variable end with its old name. |
| `ClearMem()` | Frees every variable except #newvar, #delnotifyq and #notifyq. |
| `Count As Long`, `length() As Integer` | The number of variables. |
| `Variables(Optional Filter As String = "*") As String[]` | The names matching the Like filter, as this process sees them: its private names plain, other trees' private copies hidden, env backed names included. |
| `VariableList() As String` | All stored names, separated by " , ". |
| `Vars As Collection` | A Collection of every variable's value by name, read when it is called. |
| `Len(Symbol As String) As Integer` | The length of the stored value; for a string its current length. |
| `AsObject(Symbol As String) As Variant` | The SharedMemSymbol of a simple variable, the managing object of a Buffer or Element. |
| `Element(RootVar As Variant, Symbol As String, Index As Integer, DataType As Integer, Optional iLen As Integer = -1) As Element` | Makes the variable Symbol, a typed view at offset Index into the buffer RootVar. SharedMem["Symbol"] reads and writes it under the lock, the returned Element without it. |
| `NamedAlloc(Symbol As String, MemSize As Integer, MyObject As Variant) As Pointer` | Makes a variable that is a raw block of MemSize bytes, managed by MyObject (a Buffer). |

#### Notifications

| Member | Description |
|---|---|
| `NotifyChange(Symbol As String, NotifyObject As Object, Optional iTimeOut As Long = -1, FunctionName As String = "") As Boolean` | Calls NotifyObject.FunctionName(Value, Name), Symbol & "_changed" by default, when Symbol is changed by any process. iTimeOut -1 (Repeat): every change; 0 (Once): the next change only. |
| `NotifyCancel(Symbol As String, NotifyObject As Object)` | Ends a NotifyChange wait; Null as NotifyObject ends the first wait on Symbol. |
| `NotifyNew(NotifyObject As Object, Optional FunctionName As String = "") As Boolean` | Calls FunctionName(Value, Name), newvar_created by default, once for each variable made by an assignment in any process. |
| `NotifyNewCancel(NotifyObject As Object)` | Ends NotifyNew. |
| `NotifyDeleted(NotifyObject As Object, Optional FunctionName As String = "") As Boolean` | Calls FunctionName(Name), var_deleted by default, once for each variable freed in any process. |
| `NotifyDelCanceled(NotifyObject As Object)` | Ends NotifyDeleted. |
| `CheckNotify()` | Calls the notify functions of the events that came in, for a program that waits without the event loop and without SharedMem calls. |
| `NotifyList() As String[]` | The waits of this process: variable, timeout, last write time, pid, function, class. |
| `NotifyWaiting() As String[]` | For each variable some process waits for: name, type, number of waiting processes, then this process's waits on it. |
| `Repeat`, `Once` | The constants -1 and 0 for iTimeOut. |

#### Files and images

| Member | Description |
|---|---|
| `Sync(Optional Symbol As String = ".", FileName As String = ".") As Boolean` | Symbol ".": saves every variable to an image, as End does, without ending. A name: writes that variable (WriteVarTo). |
| `Save(Optional Symbol As String = ".", FileName As String = "") As Boolean` | The same as Sync. |
| `Restore(Optional Symbol As String = "", FileName As String = "") As Boolean` | "" or ".": ends and begins again from the image. A name: reads that variable (ReadVarFrom). |
| `Merge(Optional FileName As String = ".") As Boolean` | Adds the variables of an image, replacing those of the same name. Names starting with # are never loaded. |
| `WriteVarTo(Symbol As String, Optional FileName As Variant = "", bSync As Boolean = False) As Integer` | Writes one variable with its type and size to a file, DefaultSaveLocation & Symbol by default, or to an open File. |
| `ReadVarFrom(Symbol As String, Optional FileName As Variant = "", bSync As Boolean = False) As Integer` | Reads a variable written by WriteVarTo, under the name Symbol; a variable of that name is replaced. FileName may be another variable's file, "stdin" or an open File. |
| `write(wFile As File, Symbol As String, Optional iLength As Integer = 0) As Integer` | Writes the raw value, no type or size, iLength bytes (0: all) to wFile, returns the bytes written. |
| `read(rFile As File, Symbol As String, Optional iLength As Integer = 0) As Integer` | Reads raw bytes from rFile into the value, returns the bytes read. |
| `SetDefaultDirectory(LocationName As String)` | Sets DefaultSaveLocation, making the directory when it is missing. |
| `DefaultSaveLocation As String` | Where files without a directory go, ~/vars/ by default. |
| `LastMemorySync As String` | The last image file used. |

#### Private and env backed names

| Member | Description |
|---|---|
| `SetPrivate(Names As String[], Tag As String)` | Makes Names private to this process and its children, stored as name@Tag. An empty Tag turns it off. |
| `AddPrivate(Name As String)` | Adds one private name, also for programs started later. |
| `FreePrivate()` | Frees this tree's private copies; the process that made the tag calls it before End. |
| `FreeStalePrivate()` | Frees the private copies of trees whose root process is gone. |
| `PrivateName(Symbol As String) As String` | The stored name: name@tag for a private name, else the name. |
| `PlainName(sName As String) As String` | The name to show: this tree's name@tag as name. |
| `PrivateTag As String` | The tag set by SetPrivate. |
| `SetEnvBacked(Name As String, EnvName As String)` | Makes Name the environment variable EnvName of each process, see Environment backed variables. |
| `IsEnvBacked(Name As String) As Boolean` | True when Name is env backed. |

#### Memory and diagnostics

| Member | Description |
|---|---|
| `SizeMem As Long` | Read only. Bytes of variable memory in all, from the first variable block to the end, the control header excluded. Memory made by Begin grows when it is full, SizeMem with it. |
| `FreeMem As Long` | Read only. Bytes not in use: the memory never allocated plus the freed blocks waiting to be used again. Read under the lock. |
| `UsedMem As Long` | Read only. Bytes the variables take now, SizeMem - FreeMem. |
| `used() As Integer` | Bytes from the first variable block to the end of the last one allocated; freed blocks in between still count, UsedMem does not count them. |
| `CollectMemLen As Integer` | Size of the symbol table segment, 1512000 by default; set it before Begin. |
| `SymbolTableDefaultLength As Integer` | Memory size Begin uses when its image file is missing. |
| `ShmAlloc(MemSize As Integer) As Pointer`, `ShmTryAlloc(MemSize As Integer) As Pointer` | Allocate a raw block, MemSize including the AllocHeaderLen header, and return its offset. ShmAlloc raises when the memory is full, ShmTryAlloc returns Null and sets LastAllocError. The caller holds the lock. |
| `ShmFree(MemoryPointer As Pointer)` | Frees a raw block; the caller holds the lock. |
| `ShmFreeChk(DataSize As Integer) As Pointer` | A free block of at least DataSize bytes taken from the free list, Null when there is none. |
| `ListAllBlocks() As Pointer[]`, `ListFreeBlocks() As Pointer[]`, `ListFreeBlockLen() As Integer[]` | The allocated blocks, the free blocks and their lengths. |
| `_varptr(Symbol As String) As Pointer`, `RealAddress(Symbol As String) As Pointer` | The offset, or the mapped address, of a variable's data. Memory that grows may move: use a real address at once. |
| `PhysicalAddress(OffsetAddress As Pointer) As Pointer` | The mapped address of an offset. |
| `GetVarByAddress(Addr As Long) As String` | The variable whose block starts at Addr, name:data for its storage block. |
| `_print(Optional ShortForm As Boolean = False)`, `PrintSummary()` | Print the memory layout, the blocks and the variables, or only the totals. |
| `DumpMem(mPointer As Pointer, IntLength As Integer, Optional Filename As String)` | Writes IntLength bytes from offset mPointer to a file, ~/Desktop/dumpfile.ghex by default. |
| `DataTypes As String[]` | The type names by Gambas type number. |
| `LockError`, `LastAddError`, `LastAllocError` As String | Why the last lock, table add or allocation failed. |
| `NamedMemName As String`, `NamedMemHandle`, `NamedMemCollectionHandle` As Integer | The named segment of this process and its file handles. |

#### Internal

`SymbolTable` (the shared table), `UserMem` and `ColMem` (the two segments), `TableLock()` and `TableUnlock()`
(the recursive lock), `Add(LSymbol As SharedMemSymbol) As Boolean`, `_Symbol(Symbol As String) As SharedMemSymbol`,
`_varLen(Symbol As String) As Integer`, `_write`, `_read` and `_serialize` (the image format), `DoInit()`, `_init()`,
`MemoryAddress`, `MemSigConst`, `key`, the header offsets (`AllocHeaderLen`, `LenOffset`, `WaitOffset`,
`LastWriteOffset`, `DataOffset`, `ArrayDefOffset`, `ArrayLenOffset`, `SharedMemoryControlHeader`,
`SharedMemoryControlLength`), and the enum `ShmTypeStd, ShmTypeAry, ShmTypeBuf, ShmTypeElement`.

