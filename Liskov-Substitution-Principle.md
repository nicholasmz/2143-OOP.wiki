# Liskov Substitution Principle  

**Definition:**  
The **Liskov Substitution Principle (LSP)** states that objects of a superclass should be replaceable with objects of a subclass **without breaking the program’s behavior**.  

In other words, subclasses should behave in a way that does not violate the expectations of the parent class.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Base class
class Bird {
public:
    virtual void fly() const {
        cout << "This bird can fly!" << endl;
    }
};

// Subclass that respects LSP
class Sparrow : public Bird {
public:
    void fly() const override {
        cout << "Sparrow is flying!" << endl;
    }
};

// BAD EXAMPLE: Violates LSP
class Penguin : public Bird {
public:
    void fly() const override {
        // Penguins cannot fly, but overriding fly() breaks expectations
        cout << "Error: Penguins cannot fly!" << endl;
    }
};

int main() {
    Bird* b1 = new Sparrow();
    b1->fly(); // Works fine

    Bird* b2 = new Penguin();
    b2->fly(); // Violates the principle

    delete b1;
    delete b2;

    return 0;
}
```

**Note:**  
To follow LSP correctly, `Penguin` should not inherit from `Bird` if it cannot fulfill the contract (flying). Instead, we might design separate hierarchies like `FlyingBird` and `NonFlyingBird`.  
