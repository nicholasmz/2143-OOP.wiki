# Public / Private / Protected  

**Definition:**  
C++ provides three main access specifiers to control how class members (variables and methods) are accessed:  

- **public:** Accessible from anywhere in the program.  
- **private:** Accessible only within the class itself. (default for classes)  
- **protected:** Accessible within the class and by derived classes.  

They are essential for implementing **encapsulation** and controlling how data is exposed.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

class Example {
public:         // accessible everywhere
    int pubVar;

protected:      // accessible in this class + derived classes
    int protVar;

private:        // accessible only inside this class
    int privVar;

public:
    Example() : pubVar(1), protVar(2), privVar(3) {}

    void showVars() {
        cout << "Public: " << pubVar << endl;
        cout << "Protected: " << protVar << endl;
        cout << "Private: " << privVar << endl;
    }
};

class Derived : public Example {
public:
    void accessVars() {
        cout << "Accessing public in Derived: " << pubVar << endl;
        cout << "Accessing protected in Derived: " << protVar << endl;
        // cout << privVar;  // ❌ Error: private not accessible
    }
};

int main() {
    Example obj;
    cout << "Public directly: " << obj.pubVar << endl;
    obj.showVars();

    Derived d;
    d.accessVars();

    // cout << obj.protVar; // ❌ Error: protected not accessible
    // cout << obj.privVar; // ❌ Error: private not accessible
}
```
