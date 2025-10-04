# Virtual Functions  

**Definition:**  
A virtual function is a function in a base class that can be overridden in a derived class. It enables **runtime polymorphism**, meaning the function that gets executed is determined at runtime based on the type of object being pointed to, not the type of the pointer.  

Think of it as giving each derived class the ability to define its own version of a function while still sharing the same interface.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

class Animal {
public:
    virtual void speak() {   // virtual function
        cout << "Animal makes a sound" << endl;
    }
};

class Dog : public Animal {
public:
    void speak() override {  // overrides base class function
        cout << "Dog barks" << endl;
    }
};

class Cat : public Animal {
public:
    void speak() override {
        cout << "Cat meows" << endl;
    }
};

int main() {
    Animal* a1 = new Dog();
    Animal* a2 = new Cat();

    a1->speak();  // Dog barks
    a2->speak();  // Cat meows

    delete a1;
    delete a2;
}
```
