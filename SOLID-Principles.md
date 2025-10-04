# Single Responsibility Principle  

**Definition:**  
The **Single Responsibility Principle (SRP)** states that a class should have **only one reason to change**.  
In other words, each class should handle only one responsibility or functionality.  

This keeps code easier to understand, test, and maintain.  

---

### C++ Example
```cpp
#include <iostream>
#include <string>
using namespace std;

// BAD EXAMPLE: Class with multiple responsibilities
class User {
public:
    string name;
    void saveToDatabase() {
        cout << "Saving user to database" << endl;
    }
    void printUser() {
        cout << "User: " << name << endl;
    }
};

// GOOD EXAMPLE: Split responsibilities
class UserData {
public:
    string name;
};

class UserRepository {
public:
    void save(const UserData& user) {
        cout << "Saving " << user.name << " to database" << endl;
    }
};

class UserPrinter {
public:
    void print(const UserData& user) {
        cout << "User: " << user.name << endl;
    }
};

int main() {
    UserData user;
    user.name = "Alice";

    UserRepository repo;
    repo.save(user);

    UserPrinter printer;
    printer.print(user);

    return 0;
}
```
