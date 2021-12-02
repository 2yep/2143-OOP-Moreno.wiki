# Static
> Elements that are allocated memory only once in a program in the stack.


![](https://camo.githubusercontent.com/45e339f377f188db707b4c7f90ad3933f3df0fa201e29b6a8ba13346f0914d00/68747470733a2f2f636c2e6c792f6636326635386633333033662f737461636b6d656d6f7279342e6a7067)

When the `static` keyword is used, the variable is placed in the `static` portion of memory. All `static` data is initialized to zero when it is first created. 

example:
```cpp
void countStuff() 
{  
    // static variable 
    static int count = 0; 
    cout << count << " "; 
      
    // value is updated and 
    // will be carried to next 
    // function calls 
    count++; 
} 
  
int main() 
{ 
    for (int i=0; i<5; i++){    
        countStuff(); 
    }
    return 0; 
} 
```

Source:
1. https://github.com/rugbyprof/2143-Object-Oriented-Programming/wiki/Static-Keyword