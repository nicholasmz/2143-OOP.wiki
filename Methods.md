**Definition:**
Methods are functions defined inside a class. They describe the behaviors or actions that objects of the class can perform.

### C++ Example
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
    Car car;
    car.brand = "Ford";
    car.year = 2020;

    car.drive();
}