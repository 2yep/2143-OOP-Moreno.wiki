# Inheritance
> The transfer of the characteristics of a class to other classes that are derived from it.

Inheritance is like composition but instead of the `has-a` relationship, it has a `is-a` relationship. 

The base, or parent, class is the base of the derived, or child, class.

Some common examples would be that a bus **is a** vehicle, or that Jack Daniels **is a** alcoholic drink.

```cpp
class A{    // parent class(base class)
protected:
  int x;
  int y;
  int z;
public:
  A():x{0},y{0},z{0}{}
  A(int x,int y, int z):x{x},y{y},z{z}{}
};

class B: public A{  // child class(derived class)
public:
  B(){
    cout<<x<<endl;
  }
};

```

Source: 
1. https://replit.com/@rugbyprof/basic-inheritance-syntax?v=1