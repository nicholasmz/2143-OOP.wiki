# Interface Segregation Principle  

**Definition:**  
The **Interface Segregation Principle (ISP)** states that no client should be forced to depend on methods it does not use.  
In practice, this means creating **smaller, more specific interfaces** rather than a single large, general-purpose one.  

This avoids bloated classes and ensures that implementations only need to provide the functionality they actually support.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// BAD EXAMPLE: A big interface
class IWorker {
public:
    virtual void work() = 0;
    virtual void eat() = 0;
};

// A robot shouldn't need to "eat"
class Robot : public IWorker {
public:
    void work() override {
        cout << "Robot is working" << endl;
    }
    void eat() override {
        // Makes no sense
        cout << "Robot doesn't eat!" << endl;
    }
};

// GOOD EXAMPLE: Smaller interfaces
class IWorkable {
public:
    virtual void work() = 0;
};

class IEatable {
public:
    virtual void eat() = 0;
};

class Human : public IWorkable, public IEatable {
public:
    void work() override {
        cout << "Human is working" << endl;
    }
    void eat() override {
        cout << "Human is eating" << endl;
    }
};

class BetterRobot : public IWorkable {
public:
    void work() override {
        cout << "Robot is working efficiently" << endl;
    }
};

int main() {
    Human h;
    BetterRobot r;

    h.work();
    h.eat();
    r.work();

    return 0;
}
```
