# Singleton Pattern  

**Definition:**  
The **Singleton Pattern** ensures that a class has **only one instance** throughout the program and provides a global point of access to it.  

This is useful when exactly one object is needed (e.g., configuration manager, logger, database connection).  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

class Singleton {
private:
    static Singleton* instance;  // static pointer to single instance
    Singleton() {}               // private constructor

public:
    // Delete copy constructor and assignment operator
    Singleton(const Singleton&) = delete;
    Singleton& operator=(const Singleton&) = delete;

    static Singleton* getInstance() {
        if (instance == nullptr) {
            instance = new Singleton();
        }
        return instance;
    }

    void showMessage() {
        cout << "Singleton instance in action!" << endl;
    }
};

// Initialize static member
Singleton* Singleton::instance = nullptr;

int main() {
    // Accessing the singleton
    Singleton* s1 = Singleton::getInstance();
    Singleton* s2 = Singleton::getInstance();

    s1->showMessage();

    // Both pointers point to the same instance
    cout << "s1 == s2 ? " << (s1 == s2 ? "true" : "false") << endl;

    return 0;
}
```
