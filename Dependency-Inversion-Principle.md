# Dependency Inversion Principle  

**Definition:**  
The **Dependency Inversion Principle (DIP)** states that:  
1. High-level modules should not depend on low-level modules. Both should depend on abstractions.  
2. Abstractions should not depend on details. Details should depend on abstractions.  

This principle encourages the use of **interfaces or abstract classes** to reduce tight coupling between classes.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Abstraction
class IMessageSender {
public:
    virtual void sendMessage(const string& msg) = 0;
};

// Low-level modules
class EmailSender : public IMessageSender {
public:
    void sendMessage(const string& msg) override {
        cout << "Sending Email: " << msg << endl;
    }
};

class SMSSender : public IMessageSender {
public:
    void sendMessage(const string& msg) override {
        cout << "Sending SMS: " << msg << endl;
    }
};

// High-level module depends on abstraction, not concrete classes
class Notification {
private:
    IMessageSender* sender;  // depends on abstraction
public:
    Notification(IMessageSender* s) : sender(s) {}
    void notify(const string& msg) {
        sender->sendMessage(msg);
    }
};

int main() {
    EmailSender email;
    SMSSender sms;

    Notification n1(&email);
    Notification n2(&sms);

    n1.notify("Hello via Email!");
    n2.notify("Hello via SMS!");

    return 0;
}
```
