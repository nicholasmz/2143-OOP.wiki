# Factory Method Pattern  

**Definition:**  
The **Factory Method Pattern** defines an interface for creating objects but lets subclasses decide which class to instantiate.  
It helps in delegating the object creation process to child classes, making code more flexible and decoupled.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Product interface
class Shape {
public:
    virtual void draw() const = 0;
};

// Concrete Products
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

// Creator (Factory)
class ShapeFactory {
public:
    virtual Shape* createShape() const = 0;
};

// Concrete Factories
class CircleFactory : public ShapeFactory {
public:
    Shape* createShape() const override {
        return new Circle();
    }
};

class SquareFactory : public ShapeFactory {
public:
    Shape* createShape() const override {
        return new Square();
    }
};

int main() {
    ShapeFactory* factory1 = new CircleFactory();
    Shape* shape1 = factory1->createShape();
    shape1->draw();

    ShapeFactory* factory2 = new SquareFactory();
    Shape* shape2 = factory2->createShape();
    shape2->draw();

    // Cleanup
    delete shape1;
    delete shape2;
    delete factory1;
    delete factory2;

    return 0;
}
```
