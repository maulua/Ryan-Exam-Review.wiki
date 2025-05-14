# CMSC 202 Spring 2025 Exam 2 Review Worksheet Answers

**General Concepts**

This review covers chapters 1, 2, 3, 4, 5, 6, 7, 8, 10, 14, and the linked list portion of chapter 17.  It also includes topics from lab materials, debugging, and makefiles.

**Fill-in-the-Blanks**

1.  Child classes can **inherit**, **override**, & **extend** parent class behaviors.

    *   **Inherit:** A child class automatically receives members of its parent.
        ```cpp
        class Animal { public: void eat() {} };
        class Dog : public Animal {}; // Dog inherits eat()
        ```
    *   **Override:** A child class provides its own implementation of a parent's function.
        ```cpp
        class Animal { virtual void makeSound() {} };
        class Cat : public Animal { void makeSound() override {} }; // Cat overrides makeSound()
        ```
    *   **Extend:** A child class adds new members that don't exist in the parent.

2.  Dynamically allocated memory that is no longer pointed to by any pointer variable causes a **memory leak**.

    ```cpp
    int* ptr = new int;
    ptr = nullptr; // Memory leak! Original memory is lost.
    ```

3.  The **destructor** deallocates the memory occupied by the nodes of a list when the class object goes out of scope.

    ```cpp
    class LinkedList {
        ~LinkedList() { /* Deallocate memory */ }
    };
    ```

4.  **Encapsulation** is a form of information hiding and abstraction.

    ```cpp
    class BankAccount {
    private:
        double balance; // Hidden
    public:
        double getBalance() {} // Abstraction
    };
    ```

5.  The name of the function to overload the operator <= is **operator<=**.

    ```cpp
    class Point {
        bool operator<=(const Point& other) {}
    };
    ```

6.  Each node of a linked list must store the data as well as the **address (or pointer)** of the next node in the list.

    ```cpp
    struct Node {
        int data;
        Node* next; // Pointer to next node
    };
    ```

7.  The ability to reuse objects already defined, perhaps for a different purpose, with modification appropriate to the new purpose, is referred to as **inheritance**.

8.  I have a pointer, nodePtr to a node that is a struct in a linked list. I want to access the member named data. I do this using the expression **nodePtr->data**.

    ```cpp
    struct Node { int data; };
    Node* nodePtr;
    int value = nodePtr->data;
    ```

9.  In C++, `*` is called the dereferencing operator.

    ```cpp
    int x = 10;
    int* ptr = &x;
    int value = *ptr; // Dereferencing ptr
    ```

10. The components of a class are called the **members** of the class.

11. When a class inherits from another class, **private** properties are inherited from the parent class but are not directly accessible by the Child class.

    ```cpp
    class Base { private: int x; };
    class Derived : public Base {
        // Cannot directly access x
    };
    ```

12. To **override** a public member function of a base class in the derived class, the corresponding function in the derived class must have the same name, number, and types of parameters.

    ```cpp
    class Base { virtual void foo() {} };
    class Derived : public Base { void foo() override {} }; // Same signature
    ```

13. **Enumerations (or enums)** are a type of variable used to set up collections of named constants.

    ```cpp
    enum Color { RED, GREEN, BLUE };
    ```

14. To guarantee that the member variables of a class are initialized, you use **initialization lists (or a constructor)**.

    ```cpp
    class MyClass {
        int x;
    public:
        MyClass(int a) : x(a) {} // Initialization list
    };
    ```

15. Aggregation is an example of a(n) **has-a** relationship.

    ```cpp
    class Engine {};
    class Car {
        Engine* engine; // Car has-a Engine (aggregation)
    };
    ```

16. The preprocessor directive **#ifndef** is used to prevent multiple inclusions of a header file in a program.

    ```cpp
    #ifndef MY_HEADER_H
    #define MY_HEADER_H
    // Header content
    #endif
    ```

**Short Answer**

17. Pass by reference vs. Pointers:
    *   Similar: Both allow modification of the original variable, avoid copying.
    *   Different: References have simpler syntax, cannot be null, cannot be reassigned after initialization.
    ```cpp
    void modifyByReference(int& x) { x = 20; }
    void modifyByPointer(int* x) { if (x) *x = 30; }
    ```

18. Scope of variable in 'while' loop:
    Limited to the body of the while loop.
    ```cpp
    while (int i = 0; i < 10; ++i) { /* i is only accessible here */ }
    ```

19. Virtual Functions and Polymorphism:
    Used for runtime polymorphism.  Base class pointers can point to derived class objects, and the correct function is called at runtime.
    ```cpp
    class Animal { virtual void makeSound() {} };
    class Dog : public Animal { void makeSound() override {} };
    Animal* animal = new Dog();
    animal->makeSound(); // Calls Dog::makeSound()
    ```

20. const pass-by-reference parameter:
    Indicates the function will not modify the original object, protects data integrity, allows passing const objects.
    ```cpp
    void print(const std::string& str) {} // str cannot be modified
    ```

21. Dynamically Allocated Arrays vs. Vectors:
    Vectors are generally preferred for safety and flexibility.  Arrays might be considered in extremely performance-critical code, interfacing with C APIs, or for learning purposes, but vectors are almost always the better choice.

**True or False**

22. (a) True
    (b) True
    (c) False
    (d) False
    (e) False
    (f) False
    (g) False
    (h) True
    (i) False
    (j) False
    (k) False
    (l) False
    (m) False
    (n) True
    (o) False

**Code Evaluation**

23. Output:
    ```
    UMBC CHALLENGE
    CHALLENGE CHALLENGE
    HACKATHON HACKATHON
    ```

24. Value of D: 7

25. Output:
    ```
    c = 456
    ```

**Debugging**

26.  *   Line 21: `class Phone : public Toy`
    *   Line 29: `Toy myTruck;`
    *   Line 32: `myPhone.SetType("Play Phone");`
    *   Line 33: `myPhone.SetMaterial("Plastic");`
    *   Line 34: `//myTruck.Zoom();`

**Coding Problems**

26. struct LightNode:
    ```cpp
    #include <string>

    struct LightNode {
        std::string type;
        bool isOn;
        LightNode* next;
    };
    ```

27. Instrument and Subclasses:
    ```cpp
    #include <string>

    class Instrument {
    public:
        Instrument(std::string name, double price) : name(name), price(price) {}

    protected:
        std::string name;
        double price;
    };

    class Guitar : public Instrument {
    public:
        Guitar(std::string name, double price, bool hasWhammyBar) : Instrument(name, price), hasWhammyBar(hasWhammyBar) {}

    private:
        bool hasWhammyBar;
    };

    class Bow {
    public:
        Bow() {}
    };

    class Violin : public Instrument {
    public:
        Violin(std::string name, double price) : Instrument(name, price), bow(new Bow()) {}
        ~Violin(){ delete bow; }
    private:
        Bow* bow; // Aggregation
    };

    class Body {};
    class Neck {};

    class Bass : public Instrument {
    public:
        Bass(std::string name, double price) : Instrument(name, price) {}

    private:
        Body body; // Composition
        Neck neck;  // Composition
    };
    ```

28. Parallel Vectors for Lab Scores:
    ```cpp
    #include <vector>

    int main() {
        std::vector<int> earnedScores;
        std::vector<int> maxScores;

        earnedScores.push_back(10);
        maxScores.push_back(10);

        earnedScores.push_back(8);
        maxScores.push_back(10);

        earnedScores.push_back(9);
        maxScores.push_back(10);

        return 0;
    }
    ```

29. Overloaded Product Functions:
    ```cpp
    double product(double a, double b) {
        return a * b;
    }

    double product(double a, double b, double c) {
        return a * b * c;
    }
    ```

**Completion**

30. Student Class Completion:
    ```cpp
    class Student {
    public:
        void setName(std::string name);
        void setGPA(double gpa);
        std::string getName();
        double getGPA();
    private:
        std::string m_name; //student’s name
        double m_gpa; //student’s GPA
    };
    ```
    Main function completion:
    ```cpp
    Student bob;
    bob.setName("Bob");
    bob.setGPA(3.8);
    std::cout << bob.getName() << std::endl;
    if ( bob.getGPA() >= 3.5 )
        std::cout << "I have good grades!" << std::endl;
    ```

31. struct ToothNode:
    ```cpp
    #include <string>

    struct ToothNode {
        std::string name;
        bool extracted;
        ToothNode* next;
    };
    ```

32. Overloaded > Operator for Shoe:
    ```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    class Shoe {
    public:
        Shoe(int size, string brand) : m_size(size), m_brand(brand) {}

        bool operator>(const Shoe& other) const {
            return m_size > other.m_size;
        }

    private:
        int m_size;
        string m_brand;
    };

    int main() {
        Shoe myShoe(10, "Nike");
        Shoe theirShoe(15, "Adidas");
        cout << (myShoe > theirShoe ? "MY SHOE BIGGER" : "THEIR SHOE BIGGER") << endl;
        return 0;
    }
    ```

**Linked Lists**

33. Linked List Diagram: (See previous response for diagram)

34. Value of prev->item: Unknown (uninitialized)

35. PrintMiddle() Function: (See previous response for code)

**Makefiles**

36. Files Recompiled: `Shop.o`, `Cashier.o`, `icecream`

37. Dependencies for Shop.o: `Shop.cpp`, `Customer.h`, `Cashier.h`

38. Target for Cashier.o: `Cashier.o`

39. Meaning of `-c` flag: Compile to object file but do not link.

40. Output of Tricky Code:
    ```
    Value 1
    New Object
    Call TrickyPart
    Value 11
    Special
    After PartB
     You just killed: 11
     You just killed: 1
    end
     You just killed: 1
    ```

**How to Create the Markdown File:**

1.  **Copy the Content:** Select all the text above and copy it to your clipboard.
2.  **Open a Text Editor:** Open a plain text editor (like Notepad on Windows, TextEdit on macOS, or a similar editor on Linux). *Do not use a word processor like Microsoft Word, as it will add formatting that you don't want.*
3.  **Paste the Content:** Paste the text into the text editor.
4.  **Save the File:** Save the file with a `.md` extension (e.g., `exam_2_answers.md`). Make sure the encoding is set to UTF-8 (usually the default).

Now you have a Markdown file containing the answers. You can open it in a Markdown editor (like Visual Studio Code with a Markdown extension, Typora, or online Markdown editors) to view the formatted content.
