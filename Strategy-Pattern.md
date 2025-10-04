# Strategy Pattern  

**Definition:**  
The **Strategy Pattern** defines a family of algorithms, encapsulates each one, and makes them interchangeable.  
This allows the algorithm to vary independently from clients that use it.  

It’s often used when multiple approaches to a problem are possible and you want to switch them dynamically at runtime.  

---

### C++ Example
```cpp
#include <iostream>
using namespace std;

// Strategy interface
class PaymentStrategy {
public:
    virtual void pay(int amount) = 0;
};

// Concrete Strategies
class CreditCardPayment : public PaymentStrategy {
public:
    void pay(int amount) override {
        cout << "Paid $" << amount << " using Credit Card." << endl;
    }
};

class PayPalPayment : public PaymentStrategy {
public:
    void pay(int amount) override {
        cout << "Paid $" << amount << " using PayPal." << endl;
    }
};

// Context
class ShoppingCart {
private:
    PaymentStrategy* strategy;
public:
    ShoppingCart(PaymentStrategy* s) : strategy(s) {}
    void checkout(int amount) {
        strategy->pay(amount);
    }
};

int main() {
    // Using Credit Card strategy
    CreditCardPayment cc;
    ShoppingCart cart1(&cc);
    cart1.checkout(100);

    // Using PayPal strategy
    PayPalPayment pp;
    ShoppingCart cart2(&pp);
    cart2.checkout(200);

    return 0;
}
```
