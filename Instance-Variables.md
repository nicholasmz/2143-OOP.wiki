Instance Variables

Definition:
Instance variables are the data members (attributes) of a class. Each object of a class has its own copy of these variables.

C++ Example:

#include <iostream>
using namespace std;

class Car {
public:
    string brand;   // instance variable
    int year;       // instance variable
};

int main() {
    Car car1;
    car1.brand = "Toyota";
    car1.year = 2021;

    Car car2;
    car2.brand = "Honda";
    car2.year = 2020;

    cout << car1.brand << " - " << car1.year << endl;
    cout << car2.brand << " - " << car2.year << endl;
}