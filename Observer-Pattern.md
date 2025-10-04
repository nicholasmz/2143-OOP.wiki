# Observer Pattern  

**Definition:**  
The **Observer Pattern** defines a one-to-many relationship between objects, so that when one object (the subject) changes its state, all its dependents (observers) are notified automatically.  

This is often used in event-driven systems, GUIs, and notification services.  

---

### C++ Example
```cpp
#include <iostream>
#include <vector>
#include <string>
using namespace std;

// Observer interface
class IObserver {
public:
    virtual void update(const string& message) = 0;
};

// Subject (the one being observed)
class Subject {
private:
    vector<IObserver*> observers;
public:
    void attach(IObserver* observer) {
        observers.push_back(observer);
    }

    void notify(const string& message) {
        for (auto observer : observers) {
            observer->update(message);
        }
    }
};

// Concrete Observers
class User : public IObserver {
private:
    string name;
public:
    User(string n) : name(n) {}
    void update(const string& message) override {
        cout << name << " received notification: " << message << endl;
    }
};

int main() {
    Subject newsChannel;

    User u1("Alice");
    User u2("Bob");

    newsChannel.attach(&u1);
    newsChannel.attach(&u2);

    newsChannel.notify("Breaking News: Observer Pattern in action!");

    return 0;
}
```
