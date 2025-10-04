# Cohesion and Coupling  

**Definition:**  
- **Cohesion** measures how closely related the responsibilities of a single class are. High cohesion means a class focuses on one specific task, making it easier to maintain and understand.  
- **Coupling** measures how dependent one class is on another. Low coupling is preferred because it makes code more flexible and easier to change.  

In good design:  
- Classes should have **high cohesion** (do one thing well).  
- Systems should have **low coupling** (minimize unnecessary dependencies).  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Low Cohesion (bad example): Class does too many things
class Utility {
public:
    void saveToFile(string data) { cout << "Saving " << data << endl; }
    void sendEmail(string msg) { cout << "Sending email: " << msg << endl; }
    void calculateTax(int amount) { cout << "Tax: " << amount * 0.1 << endl; }
};

// High Cohesion (better design): Classes are focused
class FileManager {
public:
    void save(string data) { cout << "Saving " << data << endl; }
};

class EmailSender {
public:
    void send(string msg) { cout << "Sending email: " << msg << endl; }
};

class TaxCalculator {
public:
    void calculate(int amount) { cout << "Tax: " << amount * 0.1 << endl; }
};

// Example of Coupling
class Report {
private:
    FileManager fileManager;   // tightly coupled
public:
    void generate(string data) {
        fileManager.save(data);  // depends directly on FileManager
    }
};

int main() {
    // Low cohesion example
    Utility util;
    util.saveToFile("Report");
    util.sendEmail("Hi");
    util.calculateTax(100);

    // High cohesion example
    FileManager fm;
    EmailSender es;
    TaxCalculator tc;

    fm.save("Data");
    es.send("Hello");
    tc.calculate(200);

    return 0;
}
```
