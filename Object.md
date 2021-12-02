# Object 
> A unique instance of a data structure that's defined by its class. An object comprises both data members (class variables and instance variables) and methods.

An object is what is created when the constructor of a class is called. An object is its own data type with its own methods and instance variables. An object has its own state in memory. 

```cpp
class example
{
    int a = 69
    example()
    {
        cout << "constucting 69";
    }
};

int main(){
    example a; // a is an object
}
```