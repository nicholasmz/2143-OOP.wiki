# Methods  

**Definition:**  
Methods are functions that belong to a class. They describe the behaviors or actions an object can perform. A method can access and modify the data of the object it belongs to.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

class Car {
public:
    string brand;
    int year;

    // Method
    void drive() {
        cout << brand << " is driving!" << endl;
    }

    // Method with parameters
    void setYear(int y) {
        year = y;
    }
};

int main() {
    Car car1;
    car1.brand = "Toyota";
    car1.setYear(2022);

    car1.drive();
}
```