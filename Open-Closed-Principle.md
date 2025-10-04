# Open-Closed Principle  

**Definition:**  
The **Open-Closed Principle (OCP)** states that software entities (classes, functions, modules) should be:  
- **Open for extension** → You can add new behavior without modifying existing code.  
- **Closed for modification** → Existing code should not be changed when new features are added.  

This is often achieved using inheritance, interfaces, or polymorphism.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Base class (closed for modification but open for extension)
class Shape {
public:
    virtual void draw() const = 0; // abstract method
};

// Extended classes
class Circle : public Shape {
public:
    void draw() const override {
        cout << "Drawing Circle" << endl;
    }
};

class Square : public Shape {
public:
    void draw() const override {
        cout << "Drawing Square" << endl;
    }
};

// Function works for any new Shape without modification
void render(const Shape& shape) {
    shape.draw();
}

int main() {
    Circle c;
    Square s;

    render(c);
    render(s);

    return 0;
}
```
