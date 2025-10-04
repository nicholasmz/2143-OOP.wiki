**Polymorphism**

### Definition:
Polymorphism allows one interface to be used for different data types or classes.
In OOP, it often refers to the ability of methods to take different forms depending on the object.

C++ Example
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() {
        cout << "Animal speaks" << endl;
    }
};

class Dog : public Animal {
public:
    void speak() override {
        cout << "Dog barks" << endl;
    }
};

int main() {
    Animal* a1 = new Dog();
    a1->speak();  // Calls Dog's version

    delete a1;
}