# Inheritance  

**Definition:**  
Inheritance allows a class (child/derived class) to acquire the properties and behaviors of another class (parent/base class). This promotes code reuse and establishes a relationship between classes.  

Think of inheritance like a "sports car" inheriting features from the general "car" design but adding its own unique features.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Base class
class Vehicle {
public:
    string brand;

    void honk() {
        cout << "Beep! Beep!" << endl;
    }
};

// Derived class
class Car : public Vehicle {
public:
    int year;

    void drive() {
        cout << brand << " is driving!" << endl;
    }
};

int main() {
    Car myCar;
    myCar.brand = "Ford";
    myCar.year = 2022;

    myCar.honk();   // inherited from Vehicle
    myCar.drive();  // defined in Car
}
```
