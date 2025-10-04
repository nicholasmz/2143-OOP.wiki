# Templates in C++  

**Definition:**  
**Templates** allow writing generic and reusable code.  
Instead of writing the same function or class for different data types, templates let you define a blueprint that works with any type.  

There are two main kinds:  
- **Function templates** → generic functions.  
- **Class templates** → generic classes.  

---

### C++ Example

```cpp
#include <iostream>
using namespace std;

// Function template
template <typename T>
T add(T a, T b) {
    return a + b;
}

// Class template
template <typename T>
class Box {
private:
    T value;
public:
    Box(T v) : value(v) {}
    T getValue() { return value; }
};

int main() {
    // Function template usage
    cout << "Int sum: " << add(5, 10) << endl;
    cout << "Double sum: " << add(3.5, 2.1) << endl;

    // Class template usage
    Box<int> intBox(42);
    Box<string> strBox("Hello Templates");

    cout << "Box int: " << intBox.getValue() << endl;
    cout << "Box string: " << strBox.getValue() << endl;

    return 0;
}
```
