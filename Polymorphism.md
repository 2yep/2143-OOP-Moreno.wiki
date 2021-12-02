# Overloading
> The assignment of more than one behavior to a particular function. The operation performed varies by the types of objects or arguments involved.

Overloading is when you recycle the name of a method or function that does a different or similar task but pass in different arguments. 

The code below overloads an operator so that it can have multiple functionalities and fits in with the idea of Polymorphism.
```cpp
 bool operator==(const MyVector &rhs)
    {
        bool returnthis;
        MyVector other = rhs;
        if (this->size != other.size)
        {
            returnthis = false;
        }
        else
        {
            for (int i = 0; i < size; i++)
            {
                returnthis = (*this)[i] == other[i];
            }
        }
        return returnthis;
    }
```

# Virtual
> A virtual method is one that the Abstract Base Class (ABC) says must exist in child classes, but doesn't necessarily actually implement.

The virtual keyword is used when overriding a function that is passed into a derived class from the parent class.

ex:

```cpp
 
class base {
public:
    virtual void print()
    {
        cout << "print base class" << endl;
    }
 
    void show()
    {
        cout << "show base class" << endl;
    }
};
 
class derived : public base {
public:
    void print()
    {
        cout << "print derived class" << endl;
    }
 
    void show()
    {
        cout << "show derived class" << endl;
    }
};
 
int main()
{
    base* bptr;
    derived d;
    bptr = &d;
 
    // virtual function, binded at runtime
    bptr->print();
 
    // Non-virtual function, binded at compile time
    bptr->show();
}
```
output:
> print derived class
> show base class

The output shows what is being called and what is being overridden. 

Sources:
1. https://www.geeksforgeeks.org/virtual-function-cpp/
2. https://github.com/2yep/2143-OOP-Moreno/blob/main/Assignments/P03B/weapons.hpp
