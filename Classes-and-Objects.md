# Classes and Objects

**Definition:**  
A class is like a blueprint for creating objects. It describes the data (variables) and behavior (methods) that objects of that type will have.  
An object is a specific instance of a class.  

Think of a **class** like the design of a car, and an **object** as an actual car built from that design.

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

class Car {
public:
    string brand;
    int year;

    void drive() {
        cout << brand << " is driving!" << endl;
    }
};

int main() {
    Car myCar;            // object created from the class
    myCar.brand = "Ford";
    myCar.year = 2020;

    cout << "Car brand: " << myCar.brand << endl;
    myCar.drive();
}
