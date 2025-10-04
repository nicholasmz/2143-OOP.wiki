# File I/O in OOP  

**Definition:**  
**File I/O (Input/Output)** in C++ allows programs to read from and write to files.  
The `<fstream>` library provides:  
- `ifstream` → for reading from files.  
- `ofstream` → for writing to files.  
- `fstream` → for both reading and writing.  

When combined with **OOP**, classes can encapsulate file operations.  

---

### C++ Example
```cpp
#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class FileManager {
public:
    void writeToFile(const string& filename, const string& content) {
        ofstream outFile(filename);
        if (outFile.is_open()) {
            outFile << content;
            outFile.close();
            cout << "Data written to " << filename << endl;
        } else {
            cout << "Error opening file for writing." << endl;
        }
    }

    void readFromFile(const string& filename) {
        ifstream inFile(filename);
        string line;
        if (inFile.is_open()) {
            cout << "Reading from " << filename << ":" << endl;
            while (getline(inFile, line)) {
                cout << line << endl;
            }
            inFile.close();
        } else {
            cout << "Error opening file for reading." << endl;
        }
    }
};

int main() {
    FileManager fm;
    fm.writeToFile("example.txt", "Hello, File I/O with OOP in C++!");
    fm.readFromFile("example.txt");

    return 0;
}
```
