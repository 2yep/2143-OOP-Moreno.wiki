# Encapsulation
> * A language mechanism for restricting access to some of an objects components.
> * A language construct that facilitates the bundling of data with the methods operating on that data.
Friends.

Encapsulation is basically the act of dividing the class into specific protection layers(public/private/protected) based on what the user wants to be accessible and what to be secure. 

#### Anything dealing with implementation = `Encapsulation`

Bad example:
```cpp
// NOT SECURE EXAMPLE of bad ENCAPSULATION
// A little contrived, but not too out of the realm of possibility.
struct Account {
    double balance;

    // local implementation simply reduces the balance
    // and returns a bool for success
    bool withDraw (double amnt){
        if (balance - amnt > 0){
            balance -= amnt;
            return true;
        }
        return false;
    }
};

// Even using "composition" this is not secure.
class BankClient{
    Account account;

    // ...

    bool useATM(double amnt){
        // add to our balance!! Since we have access.
        account.balance += amnt;
        if(account.withDraw(amnt)){
            return true;
        }
        return false
    }
    
};
```
Good example:
```cpp
// SECURE ENCAPSULATION EXAMPLE
class Account {
// When balance private! Even derived classes cannot
// gain access to it.
private:
    double balance;
public:
// Balance can only be accessed by public methods
    bool withDraw (double amnt){
        if (balance - amnt > 0){
            balance -= amnt;
            return true;
        }
        return false;
    }
};

// Inheriting Account doesn't give access to private data members
class BankClient: public Account{
    bool useATM(double amnt){
        balance += amnt; //ERROR!!
        if(withDraw(amnt)){
            return true;
        }
        return false
    }
};
```

Sources:
1. https://github.com/rugbyprof/2143-Object-Oriented-Programming/tree/master/Assignments/13-T03