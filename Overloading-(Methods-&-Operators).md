# Polymorphism  

**Definition:**  
Polymorphism means "many forms." In OOP, it allows objects of different classes to be treated as objects of a common base class, while each object can provide its own specific behavior.  

There are two main types:  
- **Compile-time polymorphism** (method/operator overloading)  
- **Run-time polymorphism** (using virtual functions)  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Base class
class Animal {
public:
    virtual void speak() {   // virtual function for runtime polymorphism
        cout << "Animal makes a sound" << endl;
    }
};

// Derived class
class Dog : public Animal {
public:
    void speak() override {
        cout << "Dog barks" << endl;
    }
};

// Another derived class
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
