#Design Overview
The kernel of libsoft is a 3-parts architecture: symbolic operator library, linker library and runtime library
The structure of the library is similar to a compiler. 

The symbolic operator library creates a syntax for user to write a expression that represents a 
math formula (but can not be executed, that is why this expression is called 'symbolic')

The linker library takes one of many device related library which is called device library, and try to 
assemble the code piece in the device library into an equivalent but device related expression(which is called
executable in the library)

The runtime library try to run complied code, initialize the runtime environment for the expression, launch the computation, manage the memory, synchronize the device, etc.



To learn more about each part: 

- For Symbolic Library: [[Symbolic Operator Library]] 
- For Linker Library: [[Linker Library]] and [[Device Library]] 
- For Runtime Library: [[Runtime Library]] and [[Device Runtime]]

 