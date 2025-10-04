# Association, Aggregation, Composition  

**Definition:**  
These are three important types of object relationships in OOP:  

- **Association:** A general relationship where one object uses another. (e.g., a teacher teaches a student)  
- **Aggregation:** A "has-a" relationship where one object contains another, but both can exist independently. (e.g., a library has books)  
- **Composition:** A strong "has-a" relationship where one object owns another and controls its lifetime. (e.g., a car has an engine that cannot exist without the car)  

---

### C++ Example
```cpp
#include <iostream>
#include <vector>
using namespace std;

// Association: Teacher uses Student
class Student {
public:
    string name;
    Student(string n) : name(n) {}
};

class Teacher {
public:
    string name;
    Teacher(string n) : name(n) {}
    void teach(Student& s) {
        cout << name << " teaches " << s.name << endl;
    }
};

// Aggregation: Library has Books
class Book {
public:
    string title;
    Book(string t) : title(t) {}
};

class Library {
public:
    vector<Book*> books;  // Library contains books but does not own them
    void addBook(Book* b) {
        books.push_back(b);
    }
};

// Composition: Car has Engine
class Engine {
public:
    void start() {
        cout << "Engine started" << endl;
    }
};

class Car {
private:
    Engine engine;  // Car owns the Engine
public:
    void drive() {
        engine.start();
        cout << "Car is driving" << endl;
    }
};

int main() {
    // Association
    Student s("Alice");
    Teacher t("Mr. Smith");
    t.teach(s);

    // Aggregation
    Book b1("1984"), b2("The Hobbit");
    Library lib;
    lib.addBook(&b1);
    lib.addBook(&b2);
    cout << "Library contains " << lib.books.size() << " books" << endl;

    // Composition
    Car myCar;
    myCar.drive();

    return 0;
}
```
