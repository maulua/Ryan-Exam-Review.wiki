# CMSC 202 Spring 2025 Exam 3 Review Worksheet Answers

**General Concepts**

This review covers chapters 1-19.  It also includes topics from lab materials, debugging, makefiles, and concepts from projects 1-5.

**Fill-in-the-Blanks**

1.  The ability to associate multiple meanings to one function name using late (dynamic) binding is called **polymorphism**.
    *   *Explanation:* Polymorphism allows objects of different classes to respond differently to the same function call. Dynamic binding (achieved through virtual functions) determines which function to call at runtime based on the object's actual type.

2.  An iterator is a generalization of a **pointer**, commonly used for container classes.
    *   *Explanation:* Iterators provide a way to access elements in a container sequentially without exposing the underlying implementation details. They act like pointers, but with added safety and functionality.

3.  If no exception is thrown, then the **catch block** is ignored.
    *   *Explanation:* The `catch` block is only executed if an exception of the matching type is thrown within the `try` block.

4.  A recursive function is one in which the function invokes **itself**.
    *   *Explanation:* Recursion is a technique where a function calls itself to solve a smaller instance of the same problem. A base case is needed to stop the recursion.

5.  In a **shallow copy**, two pointers will point to the same object.
    *   *Explanation:* A shallow copy creates a new object, but copies the *pointers* to the data, rather than the data itself. This means that both objects share the same underlying data, and changes to the data through one object will affect the other.
        ```cpp
        class MyClass {
        public:
            int* data;
            MyClass(int value) { data = new int(value); }
            MyClass(const MyClass& other) { data = other.data; } // Shallow copy!
        };
        ```

6.  Separate compilation generally works except when using **templates**.
    *   *Explanation:* Templates require the compiler to have access to the full definition of the template class or function at the point of instantiation. This is often achieved through including the implementation in the header file or using explicit template instantiation.

7.  Two primary queue operations are **enqueue** and **dequeue**.
    *   *Explanation:* `enqueue` adds an element to the back of the queue, and `dequeue` removes an element from the front of the queue.

8.  In a queue, items are added and removed in a **First**-In, **First**-Out manner.
    *   *Explanation:* FIFO (First-In, First-Out) is the defining characteristic of a queue.

9.  When the **&** is placed in front of a variable name, it returns the address of that variable.
    *   *Explanation:* The `&` operator is the "address-of" operator.
        ```cpp
        int x = 10;
        int* ptr = &x; // ptr now holds the address of x
        ```

10. A **queue** is a linked data structure that follows the First In First Out (FIFO) convention.

11. To save the output of a command to a file the operator used is **>** (or **>>** to append).
    *   *Explanation:* `>` redirects standard output to a file, overwriting the file if it exists. `>>` appends standard output to a file.
        ```bash
        ls -l > file_list.txt  # Saves the output of ls -l to file_list.txt
        ```

12. A friend function is used to access the **private** and **protected** members of a class.
    *   *Explanation:* Friend functions are not member functions of a class, but they are granted special access to the class's private and protected members.

13. The next pointer of the **last** node in a singly linked list will have a null pointer.
    *   *Explanation:* The null pointer indicates the end of the list.

14. To search for a specific pattern in a file in Linux/Unix the command is: **grep**.
    *   *Explanation:* `grep` searches for lines in a file that match a given regular expression.
        ```bash
        grep "pattern" filename.txt
        ```

15. Consider the following recursive definition, where n is a positive integer.
    mult(1) = 1
    mult(n) = 2* mult(n - 1) +  1 if n > 1
    The value of mult(3) is **7**.
    *   *Explanation:*
        *   mult(1) = 1
        *   mult(2) = 2 * mult(1) + 1 = 2 * 1 + 1 = 3
        *   mult(3) = 2 * mult(2) + 1 = 2 * 3 + 1 = 7

16. An abstract class must contain at least one **pure virtual function**.
    *   *Explanation:* A pure virtual function is a virtual function that is declared in a base class but has no implementation. It is declared using `= 0`. Any class containing a pure virtual function is an abstract class and cannot be instantiated.

17. Templates can be used for functions as well as for **classes**.
    *   *Explanation:* Templates allow you to write generic code that can work with different data types.

18. **A pointer** to a base class may be assigned the address of a derived class object.
    *   *Explanation:* This is a key concept in polymorphism.

19. Using virtual functions is also known as **overriding** the functions.
    *   *Explanation:* While the term "overriding" is more common, using virtual functions is essential for achieving dynamic polymorphism, where the correct function is called based on the actual type of the object.

20. The flag **-g** must be used during compilation so we can use gdb on code.
    *   *Explanation:* The `-g` flag tells the compiler to include debugging information in the executable, which is necessary for using `gdb` (GNU Debugger).

**Container Matching**

21. Vector  	**E. Dynamic, sequential container, allows random access using [] or at().**
22. List	**D. Sequential. Does not support random access.**
23. Set 	**G. Sorted data structure with no duplicates. Cannot change the value of an element once added. No random access.**
24. Multiset	**B. Sorted data structure with duplicates. Cannot change the value of an element once added. No random access.**
25. Pair 	**F. Connects two items into a single object. These can be used by other containers.**
26. Map	**C. Stores key/value pairs. Keys must be unique.**
27. Multimap	**A. Stores key/value pairs. Keys does not need to be unique.**

**True or False**

28. a. **True**. Function templates allow you to write a single function definition that works with many different data types.
   ```cpp
   template <typename T>
   T max(T a, T b) { return (a > b) ? a : b; }
