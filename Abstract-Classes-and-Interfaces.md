# Abstract Classes and Interfaces  

**Definition:**  
An **abstract class** is a class that cannot be instantiated and may contain pure virtual functions (functions with no implementation). It defines a blueprint for derived classes.  

An **interface** (in C++ achieved using abstract classes with only pure virtual functions) specifies a contract that derived classes must follow.  

Think of an abstract class as a "general plan" and interfaces as "rules that must be followed."  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Abstract class
class Shape {
public:
    virtual void draw() = 0;  // pure virtual function
};

// Derived class implementing abstract class
class Circle : public Shape {
public:
    void draw() override {
        cout << "Drawing a Circle" << endl;
    }
};

// Another derived class
class Square : public Shape {
public:
    void draw() override {
        cout << "Drawing a Square" << endl;
    }
};

int main() {
    Shape* s1 = new Circle();
    Shape* s2 = new Square();

    s1->draw();
    s2->draw();

    delete s1;
    delete s2;
}
```
