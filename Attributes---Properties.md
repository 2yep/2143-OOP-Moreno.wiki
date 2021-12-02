# Attributes
> A specification that defines a property of an object, element, or file.

Attributes are one of the key features of modern C++ which allows the programmer to specify additional information to the compiler to enforce constraints(conditions), optimize certain pieces of code or do some specific code generation. In simple terms, an attribute acts as an annotation or a note to the compiler which provides additional information about the code for optimization purposes and enforcing certain conditions on it. Introduced in C++11, they have remained one of the best features of C++ and are constantly being evolved with each new version of C++.


Purpose of attributes:
* To enforce constraints on the code:
> Here constraint refers to a condition, that the arguments of a particular function must meet for its execution (precondition). In previous versions of C++, the code for specifying constraints was written in this manner.
```cpp
int f(int i)
{
	if (i > 0)
		return i;
	else
		return -1;

	// Code
}
```
> It increases the readability of your code and avoids the clutter that is written inside the function for argument checking.
```cpp
int f(int i)[[expects:i > 0]]
{
	// Code
}
```
***
# Properties 
>  A property is a special sort of class member, intermediate in functionality between a field and a method.

Unfortunately, C++ does not natively support properties. Properties in C++ involve writing out each function for each setter and getter.

```cpp
private: 
 	int x; 
public:  
 	int getX()
 	{
  		return x;
  	}
   	void setX(int value) 
   	{
   		x = value;
        }    
```




Source:
1. https://www.geeksforgeeks.org/attributes-in-c/
2. https://www.codeproject.com/Articles/118921/C-Properties