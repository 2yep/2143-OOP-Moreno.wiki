# Member Variable
> A variable that is associated with a specific object, and accessible for all its methods.

The variables in a class definition are called `member variables`.

```cpp
class Foo {
    int bar; // Member variable
  public:
    void setBar(const int newBar) { 
      bar = newBar;
    }
};

int main () {
  Foo rect; // instance variable

  return 0;
}
```
Source:
1. https://en.wikipedia.org/wiki/Member_variable