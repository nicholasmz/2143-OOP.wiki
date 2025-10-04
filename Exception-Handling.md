# Exception Handling  

**Definition:**  
**Exception handling** in C++ provides a way to deal with unexpected events or errors during program execution.  
It uses `try`, `catch`, and `throw` blocks to detect and handle errors gracefully without crashing the program.  

- **try** → Code that might cause an exception.  
- **throw** → Used to signal that an error occurred.  
- **catch** → Handles the thrown exception.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

int divide(int a, int b) {
    if (b == 0) {
        throw runtime_error("Division by zero is not allowed");
    }
    return a / b;
}

int main() {
    try {
        int result = divide(10, 0); // will throw exception
        cout << "Result: " << result << endl;
    } catch (const runtime_error& e) {
        cout << "Error: " << e.what() << endl;
    }

    cout << "Program continues after handling exception." << endl;
    return 0;
}
```
