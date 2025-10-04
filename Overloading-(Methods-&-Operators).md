# Overloading (Methods & Operators)  

**Definition:**  
Overloading allows multiple methods or operators to have the same name but work differently depending on their parameters or usage.  

- **Method Overloading:** Same method name, different parameter lists.  
- **Operator Overloading:** Giving custom meanings to operators (like `+`, `-`, `==`) for user-defined types.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

class Math {
public:
    // Method Overloading
    int add(int a, int b) {
        return a + b;
    }

    double add(double a, double b) {
        return a + b;
    }
};

class Complex {
public:
    int real, imag;

    Complex(int r, int i) : real(r), imag(i) {}

    // Operator Overloading
    Complex operator + (const Complex& other) {
        return Complex(real + other.real, imag + other.imag);
    }
};

int main() {
    Math m;
    cout << "Int add: " << m.add(5, 10) << endl;
    cout << "Double add: " << m.add(3.5, 2.5) << endl;

    Complex c1(2, 3), c2(1, 7);
    Complex c3 = c1 + c2;  // uses overloaded operator
    cout << "Complex sum: " << c3.real << " + " << c3.imag << "i" << endl;
}
```
