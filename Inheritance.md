**Definition:**
Inheritance allows one class (child/derived class) to use properties and behaviors of another class (parent/base class).
This promotes code reuse and a hierarchy between classes.

### C++ Example
#include <iostream>
using namespace std;

class Vehicle {
public:
    void start() {
        cout << "Vehicle started" << endl;
    }
};

class Car : public Vehicle {
public:
    void honk() {
        cout << "Car honks!" << endl;
    }
};

int main() {
    Car myCar;
    myCar.start();  // inherited from Vehicle
    myCar.honk();
}