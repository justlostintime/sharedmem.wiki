This is a Gambas3 component, an must be installed on the users system before it can be referenced.

# Quick Start Guide

## SharedMem UnNamed Memory
```
Public sub main()
  with sharedmem

    .begin(1512000)      ' allocate an are of 1.5 meg, Symbol table size is always 1.5meg about 800 symbols
    !Var1 = 1
    inc !Var1
    !Var1 += 23
    print !Var1
    !Var2 = true
    if !Var2 then Print "that is true"
    !Var3 = [1,2,3,4,5,6,7,8]    ' arrays and strings should be considered static single dimension arrays are special
    SharedMem["Var3",4) = 67     ' This is a way to change a single array element.
    !Var3 = "this is a stsring"
    !Var3 &= "More stuff"
    .end()

 end with
end
```
## SharedMem Named Memory

The First instance to open the named memory creates it, every other process/App/Instance simply connects to it and uses it.
The named segment is deleted after the last process using it ends.
```
Public sub main()
  with SharedMem
    .beginNamed("mymem",4000000)  ' add the force close mymem 
                                  ' if it exists already option 
                                  ' if you want to create a new mem seg always
    !Var1 = 1
    inc !Var1
    !Var1 += 23
    print !Var1
    !Var2 = true
    if !Var2 then Print "that is true"
    !Var3 = [1,2,3,4,5,6,7,8]    ' arrays and strings should be considered static single dimension arrays are special
    SharedMem["Var3",4) = 67     ' This is a way to change a single array element.
    !Var3 = "this is a stsring"
    !Var3 &= "More stuff" 
    .end()
  end with
end
```