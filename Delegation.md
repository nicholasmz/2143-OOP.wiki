# Delegation  

**Definition:**  
Delegation is a design principle where one object hands off (or delegates) a task to another object. Instead of doing everything itself, an object makes use of another class to perform certain behavior.  

This promotes code reuse and flexibility because responsibilities can be shared across different classes.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Helper class
class Engine {
public:
    void start() {
        cout << "Engine starting..." << endl;
    }
};

// Main class using delegation
class Car {
private:
    Engine engine;  // Car delegates work to Engine
public:
    void drive() {
        engine.start();  // delegation
        cout << "Car is driving" << endl;
    }
};

int main() {
    Car myCar;
    myCar.drive();
    return 0;
}
```
