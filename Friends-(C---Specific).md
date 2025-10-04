# Friends (C++ Specific)  

**Definition:**  
In C++, a **friend** is a function or class that is given special access to the private and protected members of another class.  
- Declared with the `friend` keyword inside a class.  
- Useful when an external function or another class needs deep access without breaking encapsulation.  
- Commonly used for operator overloading and helper functions.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

class Box {
private:
    int width;

public:
    Box(int w) : width(w) {}

    // Declare a friend function
    friend void printWidth(Box b);
};

// Friend function can access private members
void printWidth(Box b) {
    cout << "Box width: " << b.width << endl;
}

class Secret {
private:
    string code;

public:
    Secret(string c) : code(c) {}

    // Friend class can access private members
    friend class Hacker;
};

class Hacker {
public:
    void reveal(Secret s) {
        cout << "Hacked secret: " << s.code << endl;
    }
};

int main() {
    Box b(10);
    printWidth(b); // Friend function accessing private member

    Secret sec("TOP-SECRET");
    Hacker h;
    h.reveal(sec); // Friend class accessing private member
}
```
