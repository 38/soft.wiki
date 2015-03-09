#What is this?
libsoft is a domain-specific language embedded in C++ implemented by C++ templates
for numerical partial differential equation solving. 
It provides programmer a high-level interface to describe the mathematical formulas such as
```f <<= Div< X >(g)```

which means assign the divergence of g on the X direction to the field f.

SOFT generates the executable code in compile time for multiple devices. 
The library also hides the device details to the programmer. 

The libsoft is aimed alternative project of Nebo domain-specific language for PED solving. 
I am trying to make the code better designed and organized than Nebo project. 

I have made the libsoft flexible and easy to maintain for the library developer. The philosophy of
SOFT is use a tiny but expressive kernel to express everything we want. 

#Want more?

To learn how to use the APIs and Interfaces, please read [[API Documentation]]

To learn how to extend or hack the library, please read [[Design Documents]] 


