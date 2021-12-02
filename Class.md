# Class 
> An extensible template for creating objects, providing initial values for state and implementations of behavior.

Classes can be thought of as 3-compartment boxes:
* Name
* Data Members
* Member functions(methods)

> The data member and member functions are collectively called `class members`.
> The syntax of defining a class consists of two sections:
> * `class declaration`
> * `class implementation(also called definition)`.

```cpp
// Class Declaration Section - in Header file
class ClassName {
private:
   private-data-members
   private-member-functions
public:
   public-data-members
   public-member-functions
};  // Class declaration must end with a semi-colon
 
// Class Implementation Section - in the Implementation file
member-function-definitions
```



Source:
1. http://www.ntu.edu.sg/home/ehchua/programming/cpp/cp6_Inheritance.html
2. https://github.com/rugbyprof/2143-Object-Oriented-Programming/wiki/Class