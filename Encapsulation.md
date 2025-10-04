**Definition:**
Encapsulation is the practice of bundling data (variables) and methods that operate on the data into a single unit (a class).
It also hides internal details from the outside using access modifiers like private, public, and protected.

### C++ Example
#include <iostream>
using namespace std;

class BankAccount {
private:
    double balance;  // hidden from outside

public:
    BankAccount(double b) { balance = b; }

    void deposit(double amount) {
        balance += amount;
    }

    double getBalance() {
        return balance;
    }
};

int main() {
    BankAccount acc(1000);
    acc.deposit(500);

    cout << "Balance: " << acc.getBalance() << endl;
}