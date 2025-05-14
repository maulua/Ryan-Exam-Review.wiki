# CMSC 202 Spring 2025 Exam 1 Review Worksheet

**General Concepts**

This review covers chapters 1, 2, 3, 4, 5, the section on structures and classes in chapter 6, and the pointers part of chapter 10.

**Fill-in-the-Blanks**

1.  Fill in the blank or blanks with the most appropriate answer:
    a)  When one control statement is located within another, it is said to be **nested**.
    b)  `\n` and `\t` are both example of a **escape sequence**.
    c)  How many indexed variables does the following array have? **12**
        `int myArray[12]={1,2,3,6,5,4,7,1,2};`
    d)  In the statement `cout << *p1;` the `*` is called the **dereference operator**.
    e)  If nothing within a while loop ever causes the condition to become false, a(n) **infinite loop** may occur.
    f)  In a switch statement, if the value of the expression does not match any of the case values, the statements following the **default** label execute.
    g)  To use the functions for manipulating and comparing c-strings, you must include **cstring** (or `string.h`).
    h)  In C++, `::` is called the **scope resolution operator**.
    i)  A **type cast** is a way of changing a value of one type to a value of another type.
    j)  The **extraction** operator always follows the `cin` object, and the **insertion** operator follows the `cout` object.
    k)  By default, all members of a class are **private**.
    l)  If a variable is passed by **reference**, then when the formal parameter changes, the actual parameter also changes.
    m) To use `setw`, you need to `#include` the library **iomanip**.
    n) When more than one function has the same name, they are called **overloaded** functions.
    o) The **scope** of a variable is where that variable can be used.
    p) Name the six comparison operators in C++? Include their name and their meaning:
        *   **==** equal to
        *   **!=** not equal to
        *   **>** greater than
        *   **<** less than
        *   **>=** greater than or equal to
        *   **<=** less than or equal to

**True or False**

2.  True or False? If false, state why (or provide a counterexample).
    a)  **False**. The amount of memory used by an array depends on the number of elements it can hold *and* the size of the data type of those elements.  For example, `int myArray[10]` takes up more memory than `char myArray[10]`.
    b)  **True**. A structure has member variables, like an object, but they are usually all public and accessed directly with the dot operator, instead of by calling member functions.
    c)  **False**. The only difference between C-strings and string objects is how they are declared and internally stored. They are used exactly the same way.
        *String objects offer a lot more functions than C-strings.
    d)  **True**. An expression in a C++ if statement that evaluates to 5, -5, or for that matter anything other than 0, is considered true.
    e)  **False**. In the following statement, only `p1` is a pointer. `p2` is just an `int`.
        `int* p1, p2;`
    f)  **False**. When you make a function call, the order of the arguments you send *does* matter. The arguments are mapped to the parameters based on their position in the function call.
    g)  **False**. In the statement `cin >> x;`, x can be a variable, but not an expression.
    h)  **True**. These three statement all do the same thing:
        *   `int *r;`
        *   `int* r;`
        *   `int * r;`
    i)  **True**. C++ does not perform array bounds checking at runtime. This means that if you access an element outside the bounds of the array, the program may crash, or it may behave unpredictably.
    j)  **False**. If the value of dollars is 5.0, the following statement will output 5.0000 to the monitor:
        `cout << fixed << showpoint << setprecision(4) << dollars << endl;`
        The output would be "5.0000". `setprecision(4)` sets the precision to 4 digits *after* the decimal point when `fixed` is used.
    k)  **False**. The `&` operator, also known as the address operator, returns the memory address of a variable.
        The * is called the dereference operator.

**Code Completion/Creation**

3.  Write a simple C++ program that has the following conditions:
    a)  Write a function named divide that takes in two ints and returns the first divided by the second
    b)  Add the code for it the second int has a default value of 5.

    ```cpp
    #include <iostream>

    double divide(int num1, int num2 = 5) {
        if (num2 == 0) {
            std::cerr << "Error: Division by zero!" << std::endl;
            return 0.0; // Or throw an exception
        }
        return static_cast<double>(num1) / num2;
    }

    int main() {
        std::cout << divide(10, 2) << std::endl;  // Output: 5
        std::cout << divide(10) << std::endl;     // Output: 2
        return 0;
    }
    ```

4.  Debugging:

    ```cpp
    #include <iostream>
    using namespace std;
    const int NUM_SCORES = 3;
    double average(int scores[]); //Correction 1: Added []
    int main () {
     int scores[NUM_SCORES];
     for(int i = 0; i < NUM_SCORES;i++){ //Correction 2: Changed i to 0
     cout << "Enter score #" << i+1 << ":" << endl;
     cin >> scores[i]; //Correction 3: Changed i+1 to i
     }
     cout << "The average score was: " << average(scores) << endl; //Correction 4: Function call
     return 0;
    }
    double average(int scores[]){
     int total = 0;
     for(int i = 0;i < NUM_SCORES;i++){
     total += scores[i];
     }
     return static_cast<double>(total)/NUM_SCORES; //Correction 5: Type cast
    }
    ```

    Line Number | Correction
    ------- | --------
    5 | `double average(int scores[]);` | Added `[]` to indicate `scores` is an array.
    9 | `for(int i = 0; i < NUM_SCORES;i++){` | Changed `i` to 0.
    11 | `cin >> scores[i];` | Changed `i+1` to `i`.
    13 | `cout << "The average score was: " << average(scores) << endl;` |  Call the average function.
    19 | `return static_cast<double>(total)/NUM_SCORES;` | Type case total to a double.

**Code Completion**

5. a) Given the function prototype: `void myFunction(int i, char j, string k);` fill in the blanks with valid arguments for the function call:

    ```cpp
    int main() {
        int num = 10;
        char letter = 'A';
        std::string text = "Hello";
        myFunction(num, letter, text);
        return 0;
    }
    ```

    So, the completed line would be: `myFunction(num, letter, text);`
   *Note: There is no return value, so you should not put cout in front of it.

   b) Outputs b e e p :

    ```cpp
    #include <iostream>
    #include <string>

    int main (){
        char myString[] = "beekeep";
        for (int i = 0; i < std::strlen(myString) ; i+=2)
        std::cout << myString[i] << " ";
        std::cout << std::endl;
        return 0;
    }
    ```

   c) Sets a pointer and outputs 12

    ```cpp
    #include <iostream>

    int main () {
        int x = 8, y = 10;
        int *ptr1 = &x;
        int *ptr2 = &y;
        ptr1 = ptr2;
        *ptr2 = 12;
        std::cout << *ptr1 << std::endl;
        return 0;
    }
    ```

   d) Inputs data for three students and then outputs it:

    ```cpp
    #include <iostream>
    #include <string>
    using namespace std;

    struct Student{
        string name;
        int stuID;
    };
    int main () {
        const int NUM_INPUT = 3;
        int counter = 0;
        Student myClass[NUM_INPUT];
        for(int i = 0; i < NUM_INPUT; i++){
            cout << "Enter name:" << endl;
            getline(cin, myClass[i].name);
            cout << "Enter Student ID:" << endl;
            cin >> myClass[i].stuID;
            if(cin.peek() == '\n')
                cin.ignore();
        }
        while(counter < NUM_INPUT){
            cout << myClass[counter].name << " "
                 << myClass[counter].stuID << endl;
            counter++;
        }
    }
    ```

**Coding Problems**

6.  Write the C++ code that reads an integer from the user named input.

    ```cpp
    #include <iostream>

    void absoluteValue(int* numPtr) {
        if (*numPtr < 0) {
            *numPtr = -(*numPtr);
        }
    }

    int main() {
        int input;
        std::cout << "Enter an integer: ";
        std::cin >> input;

        absoluteValue(&input);

        std::cout << "Absolute value: " << input << std::endl;

        return 0;
    }
    ```

7.  Write a void function using two type integer call-by-reference parameters that outputs the following:

    ```cpp
    #include <iostream>

    /*
    Pre-condition: Two integer variables x and y are passed by reference.
    Post-condition: The function prints a series of numbers based on x and y.
    */
    void printSeries(int& x, int& y) {
        std::cout << "The output is: ";
        for (int i = 1; i <= 4; ++i) {
            std::cout << x * i << ", ";
        }
        std::cout << std::endl;
    }

    int main() {
        int num1 = 6;
        int num2 = 12;
        printSeries(num1, num2); // The output is: 6, 12, 18, 24,
        return 0;
    }
    ```

8.  Write a class definition for a table.

    ```cpp
    #include <string>

    class Table {
    public:
        Table(std::string name, std::string material, double length, double width)
            : tableName(name), material(material), length(length), width(width) {}

        // Mutator (setter) functions
        void setTableName(std::string name) { tableName = name; }
        void setMaterial(std::string material) { this->material = material; }
        void setLength(double length) { this->length = length; }
        void setWidth(double width) { this->width = width; }

        // Accessor (getter) functions
        std::string getTableName() const { return tableName; }
        std::string getMaterial() const { return material; }
        double getLength() const { return length; }
        double getWidth() const { return width; }

    private:
        std::string tableName;
        std::string material;
        double length;
        double width;
    };
    ```

9.  Write a simple C++ program that does the following:

    ```cpp
    #include <iostream>
    #include <vector>

    std::vector<int> populateArray(int size) {
        std::vector<int> arr(size);
        std::cout << "Enter " << size << " integers (positive and negative):\n";
        for (int i = 0; i < size; ++i) {
            std::cin >> arr[i];
        }
        return arr;
    }

    void separateAndPrint(const std::vector<int>& arr) {
        std::vector<int> positiveIntegers;
        std::vector<int> negativeIntegers;

        for (int num : arr) {
            if (num > 0) {
                positiveIntegers.push_back(num);
            } else {
                negativeIntegers.push_back(num);
            }
        }

        std::cout << "The positive integers array: ";
        for (int num : positiveIntegers) {
            std::cout << num << " ";
        }
        std::cout << std::endl;

        std::cout << "The negative integers array: ";
        for (int num : negativeIntegers) {
            std::cout << num << " ";
        }
        std::cout << std::endl;
    }

    int main() {
        int size;
        std::cout << "Enter the number of integers (equal positive and negative): ";
        std::cin >> size;

        std::vector<int> numbers = populateArray(size);
        separateAndPrint(numbers);

        return 0;
    }
    ```

**Code Evaluation (Order of Operations and Precision)**

10. Briefly describe the output of each small C++ program below.

    (a)
    ```cpp
    double x = 5.5;
    int y = 5;
    cout << (x < y ? x : y) << endl;
    ```
    Output: `5`
    Explanation: x (5.5) is not less than y (5), so y is returned. Because the conditional operator has a higher precedence, the 5 is implicitly converted to a double.

    (b)
    ```cpp
    double a = 3.5;
    int b = 6/2;
    if(a!=b)
     cout << a+b << endl;
    else
     cout << a*b << endl;
    ```
    Output: `6.5`
    Explanation: b = 6/2 = 3. a (3.5) is not equal to b (3), so a + b (3.5 + 3) = 6.5 is printed.

    (c)
    ```cpp
    int c = 20;
    double d = 20.5;
    int result = (c>=d) * d;
    cout << result << endl;
    ```
    Output: `0`
    Explanation: `c>=d` is false (0), so the result is 0 * 20.5 = 0.

    (d)
    ```cpp
    cout << 4.0 / (2 + 6) + 5 * 2
    << endl;
    ```
    Output: `10.5`
    Explanation: 4.0 / 8 + 5 * 2 = 0.5 + 10 = 10.5

    (e)
    ```cpp
    // Suppose sum, and num are int variables, and the input is 10 20 30 40. What is the output of the code?
    cin >> num;
    for (int j = 1; j <= 3; j++) {
     cin >> num;
     sum += num;
    }
    cout << sum << endl;
    ```
    Output: `90`
    Explanation: num is set to 10. Then the loop reads 20, 30, and 40, adding them to sum. The variable sum is not initialized.

    (f)
    ```cpp
    int list[] = {3, 4, 6, 5, 6};
    for (int j = 4; j > 0; j--)
     cout << list[j] << " ";
    cout << endl;
    ```
    Output: `6 5 6 4`
    Explanation: The loop iterates from j = 4 down to 1, printing the elements at those indices.

    (g)
    ```cpp
    double multiply1(int num1, int num2 = 1, int num3 = 2);
    int main () {
     int number1 = 2.5;
     int number2 = 4;
     int number3 = 2;
     cout << multiply1(number1, number2) << endl;
     return 0;
    }
    double multiply1(int num1, int num2, int num3) {
     return num1*num2*num3;
    }
    ```
    Output: `8`
    Explanation: The `multiply1` function is called with `number1` (2), `number2` (4), and the default value for `num3` (1).  2 * 4 * 1 = 8.

    (h)
    ```cpp
    int x = 10;
    int *ptr = &x;
    int y = 20;
    ptr = &y;
    y = 30;
    cout << double(*ptr) + 5.5 << endl;
    ```
    Output: `35.5`
    Explanation: `ptr` is initially points to `x`. Then, `ptr` is reassigned to point to `y`. `y` is set to 30, so `*ptr` is 30. Then, `30.0 + 5.5 = 35.5` is printed.

**Code Evaluation (Order of Operations and Precision) - Part 2**

11. Briefly describe the output of each small C++ program below.

    (a)
    ```cpp
    int num1 = 8;
    int num2 = 4;
    double num3 = 17.6;
    double num4 = 10;
    double answer = num3/num1 + num4;
    cout << answer << endl;
    ```
    Output: `12.2`
    Explanation: `17.6 / 8 + 10 = 2.2 + 10 = 12.2`

    (b)
    ```cpp
    int num1 = 8;
    int num2 = 4;
    double num3 = 17.6;
    double num4 = 10;
    int answer = num3/num1 + num4;
    cout << answer << endl;
    ```
    Output: `12`
    Explanation: `17.6 / 8 + 10 = 2.2 + 10 = 12.2`. Since `answer` is an `int`, the result is truncated to 12.

    (c)
    ```cpp
    int num1 = 8;
    int num2 = 4;
    double num3 = 17.6;
    double num4 = 10;
    double answer = num3/num2 + num4;
    cout << answer << endl;
    ```
    Output: `14.4`
    Explanation: `17.6 / 4 + 10 = 4.4 + 10 = 14.4`

    (d)
    ```cpp
    int num1 = 8;
    int num2 = 4;
    double num3 = 17.6;
    double num4 = 10;
    double answer = double(int(num3)/num2 + num4);
    cout << answer << endl;
    ```
    Output:
    ```
    14
    ```
    Explanation:
    * int(num3) will truncate num3 to 17.
    * 17 / 4 is int division, so the result is 4.
    * 4 + 10 is 14.
    * the double cast will not change the number.

    (e)
    ```cpp
    int main () {
     double x = 3.0 / 2 + 2.0;
     cout << "x = " << x << endl;
     return 0;
    }
    ```
    Output: `x = 3.5`
    Explanation: 3.0 / 2 = 1.5. 1.5 + 2.0 = 3.5

    (f)
    ```cpp
    int main () {
     int num1 = 3;
     int num2 = 6;
     double z = (double)num1 / (double)num2;
     cout << "z = " << z << endl;
     return 0;
    }
    ```
    Output: `z = 0.5`
    Explanation: Casting both `num1` and `num2` to double ensures that floating-point division is performed.

    (g)
    ```cpp
    int main () {
     int num1 = 4;
     int num2 = 1;
     double t = num1 < num2 * 9.75;
     cout << t << endl;
     return 0;
    }
    ```
    Output: `1`
    Explanation: `num2 * 9.75 = 9.75`. `num1 < 9.75` is true (1).

    (h)
    ```cpp
    int main () {
     int x = 4, y = 8;
     int *ptr = &x;
     *ptr *= 0.5;
     ptr = &y;
     y = 10;
     cout << double(*ptr) + y << endl;
     return 0;
    }
    ```
    Output: `20`
    Explanation:
     *ptr *= 0.5 is the same as x = x * 0.5 which is 4 * 0.5 = 2. Since x is an int, it’s truncated to 2.
     ptr now points to y
     y is assigned to 10, so now double(*ptr) + y is double(10) + 10 = 20

I hope this comprehensive review is helpful for your exam!
