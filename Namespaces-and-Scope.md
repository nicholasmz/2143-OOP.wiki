# Namespaces and Scope  

**Definition:**  
A **namespace** is a way to organize code and avoid name conflicts in large projects.  
A **scope** defines the region of the program where a variable or function is accessible.  

- **Namespace** groups related classes, functions, and variables.  
- **Scope** controls the visibility and lifetime of variables.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Creating a namespace
namespace MathUtils {
    int add(int a, int b) {
        return a + b;
    }
}

int main() {
    int x = 5;
    int y = 10;

    // Using the namespace function
    cout << "Sum: " << MathUtils::add(x, y) << endl;

    // Scope example
    {
        int x = 20;  // Local scope variable shadows outer x
        cout << "Inner x: " << x << endl;
    }

    cout << "Outer x: " << x << endl;

    return 0;
}
```
