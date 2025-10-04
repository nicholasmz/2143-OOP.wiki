# Smart Pointers  

**Definition:**  
**Smart pointers** in C++ are objects that manage the lifetime of dynamically allocated memory.  
They automatically handle memory deallocation, reducing memory leaks and dangling pointers.  

Types of smart pointers (from `<memory>`):  
- `unique_ptr` → Owns an object exclusively.  
- `shared_ptr` → Multiple pointers can share ownership of the same object.  
- `weak_ptr` → Observes an object managed by `shared_ptr` without owning it (avoids circular references).  

---

### C++ Example
```cpp
#include <iostream>
#include <memory>
using namespace std;

class Test {
public:
    Test() { cout << "Test object created" << endl; }
    ~Test() { cout << "Test object destroyed" << endl; }
    void sayHello() { cout << "Hello from Test!" << endl; }
};

int main() {
    // unique_ptr example
    unique_ptr<Test> ptr1 = make_unique<Test>();
    ptr1->sayHello();

    // shared_ptr example
    shared_ptr<Test> ptr2 = make_shared<Test>();
    shared_ptr<Test> ptr3 = ptr2; // shared ownership
    cout << "Shared count: " << ptr2.use_count() << endl;

    // weak_ptr example
    weak_ptr<Test> weakPtr = ptr2;
    cout << "Shared count after weak_ptr: " << ptr2.use_count() << endl;

    return 0;
}
```
