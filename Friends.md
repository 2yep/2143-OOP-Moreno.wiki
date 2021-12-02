# Friends
> The friend declaration appears in a class body and grants a function or another class access to private and protected members of the class where the friend declaration appears. It is sometimes useful to allow a particular class to access private members of other class.

The friend keyword allows whatever is being declared friend to access private members and/or methods of the class it is trying to access. 

```cpp
class Dad
{
private:
    string jack_daniels;
public:
freind class Kid; // make kid friend
                  // kid can now get dads stash      
};

Class Kid
{
public:
    Kid(){}
};
```

Source:
1. https://github.com/rugbyprof/2143-Object-Oriented-Programming/blob/master/Assignments/11-T02/solution.pdf