# Abstraction
> A mechanism and practice to reduce and factor out details sot hat one can focus on few concepts at a time.

Advantages of Data Abstraction:

Helps the user to avoid writing the low level code Avoids code duplication and increases reusability. Can change internal implementation of class independently without affecting the user. Helps to increase security of an application or program as only important details are provided to the user.

Example:
```cpp
class implementAbstraction
{
    private:
        int a, b;
  
    public:
      
        // method to set values of 
        // private members
        void set(int x, int y)
        {
            a = x;
            b = y;
        }
          
        void display()
        {
            cout<<"a = " <<a << endl;
            cout<<"b = " << b << endl;
        }
};
  
int main() 
{
    implementAbstraction obj;
    obj.set(10, 20);
    obj.display();
    return 0;
}
```
Output:
* a = 10
* b = 20


Source:
https://www.geeksforgeeks.org/abstraction-in-c/?ref=gcse
