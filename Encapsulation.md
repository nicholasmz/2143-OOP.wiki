# Encapsulation  

**Definition:**  
Encapsulation is the concept of bundling data (variables) and methods that operate on that data into a single unit (class). It also restricts direct access to some components, usually by making variables private and exposing them through public methods.  

Think of encapsulation as putting important car parts inside the hood — you can use the car (methods) without directly touching the engine (data).  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

class Car {
private:
    int speed;  // private variable

public:
    // Setter method to control how speed is changed
    void setSpeed(int s) {
        if (s >= 0) {
            speed = s;
        }
    }

    // Getter method to access private variable
    int getSpeed() {
        return speed;
    }
};

int main() {
    Car myCar;
    myCar.setSpeed(100);   // modify through setter
    cout << "Car speed: " << myCar.getSpeed() << " km/h" << endl;
}
```