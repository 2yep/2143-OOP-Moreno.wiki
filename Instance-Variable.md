# Instance Variable
> A variable that is defined inside a method and belongs only to the current instance of a class.

An instance variable is a variable that is in an object of type class.

```cpp
class A{  
protected:
  int x;
  int y;
  int z;
public:
  A():x{0},y{0},z{0}{}
  A(int x,int y, int z):x{x},y{y},z{z}{}
};

int main()
{
    A a; // 'a' is now an object that contains xyz
}
```