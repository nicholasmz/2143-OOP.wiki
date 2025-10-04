# Dependency Injection  

**Definition:**  
Dependency Injection (DI) is a design principle where an object’s dependencies are provided from the outside rather than the object creating them itself.  
This reduces **tight coupling** and makes the system easier to test, maintain, and extend.  

Think of it as "plugging in" the parts an object needs, instead of the object building them itself.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Service class
class Engine {
public:
    void start() {
        cout << "Engine started" << endl;
    }
};

// Dependent class with Dependency Injection
class Car {
private:
    Engine* engine;  // dependency
public:
    // Dependency injected through constructor
    Car(Engine* e) : engine(e) {}

    void drive() {
        engine->start();
        cout << "Car is driving" << endl;
    }
};

int main() {
    Engine myEngine;        // create dependency
    Car myCar(&myEngine);   // inject dependency into Car

    myCar.drive();
}
```
