# PRG210 \- Lab 8

In this lab, you will be working with Microsoft Visual Studio 2022 to create a solution named Lab8. Within this solution, you will create a single project to implement a class. This lab is the continuation of Lab 7, so you will need the files `stock.cpp` and `stock.h` from Lab 7. Follow the instructions given below.

## Instructions for creating solution and projects

## Create a New Solution

1. Open Microsoft Visual Studio 2022\.  
2. In the Create a new project dialog, select Empty Project.  
3. Click Next.  
4. Uncheck the checkbox: "Place solution and project in the same directory".  
5. For the Project name, type Task1.  
6. Enter lab8 as the Solution name.  
7. Choose a location to save the solution. This should be: "C:\\Users\<yourusername\>\\PRG210\\Labs"  
8. Click Create. This will create the solution and project for the first task.  
9. For any subsequent tasks, follow the steps in \#2. below.

## Create Projects for Each Task

* Right-click on the Lab8 solution in the Solution Explorer.  
* Select Add, then click on New Project.  
* In the Create a new project dialog, select Empty Project.  
* Click Next.  
* Enter the name StockSystem.  
* Ensure the Location is within the Lab8 solution folder.  
* Click Create.  

## Instructions for Lab submission

* Take screenshots wherever required.  
* Name the screenshots as  (task1.jpg, task2.jpg, etc)  
* Add the screenshots in a word document in the correct order.  
* Export the word document as pdf. Name the PDF as StudentName\_Lab4.pdf.  
* Submit the pdf on Blackboard.  
* The following deductions apply:  
* Incorrect screenshot names: \-20% of overall grade.  
* Incorrect document name: \-20% of overall grade.  
* Missing username in the terminal: \-100%

## **Investigation 1: Classes with Dynamic Memory, Deep Copy, Copy Constructor, and Deep Assignment**

### **Task 1: Converting Company Name to Dynamic Memory**

* **Modify `Stock.h`**  
  * **Remove** the `std::string` type for the company name.  
  * **Add** a `char* companyName;` pointer to store the company name dynamically.  
  * **Update** the **three-arg constructor** accordingly and make sure it uses the `const` with the parameter.  
* **Modify `Stock.cpp`:**  
  * In the **default constructor**, **allocate dynamic memory** for `companyName` with the length of 8 and assign `”no name”` to `companyName` using `strcpy`.   
    **NOTE:** To use strcpy include header **\<cstring\>**  
  * In the **three-arg constructor**, **allocate dynamic memory** for `companyName` based on the length of the passed string.  
    1. To determine the length of this string, use `strlen().`  
    2. Remember to allocate space for the null terminator (`\0`) at the end of the string.  
    3. **Copy** the string into `companyName` using `strcpy`.  
  * In the **destructor**, **delete** the dynamic memory for `companyName` and set it to `nullptr`.  
* **In `main.cpp`:**

  * **Create** a Stock object, passing the company name as a C-string.  
  * **Display** the Stock details to confirm that `companyName` is stored correctly.  
  * **End** the program to verify that the destructor is called and memory is freed.  
* Save all files.  
* Build the solution.  
* Run `main.exe` from the terminal.  
* Take a screenshot of the code and output. Name it **`task1.jpg`**, and add it to **`StudentName_Lab8.doc`**.

### **Task 2: Implementing a Copy Constructor (Deep Copy)**

* **In `Stock.h`:**  
  * **Declare a copy constructor**.  
  * This constructor should allocate new memory for `companyName` and **copy** the data from `other.companyName`.  
* **In `Stock.cpp`:**  
  * **Implement** the copy constructor with the following steps:  
    * Allocate memory for `companyName` based on the length of `other.companyName`.  
    * Copy the contents of `other.companyName` into the newly allocated memory.  
    * Copy the `shares`, `share_val`  and `total_worth` normally.  
* **In `main.cpp`:**  
  * **Create** a Stock object named `original` with three-args constructor.  
  * **Construct** another Stock object named `copyOfOriginal` **by passing `original`** to the copy constructor.  
  * **Show** details of both to confirm they match exactly.  
* Save all files.  
* Build the solution.  
* Run `task_copy_constructor.exe` from the terminal.  
* Take a screenshot of the code and output. Name it **`task2.jpg`**, and add it to **`StudentName_Lab8.doc`**.

### **Task 3: Verifying Copy Constructor with `setName` Function**

* **In `Stock.h`:**  
  * Add a public member function `void setName(const char* newName);` to the `Stock` class declaration. This function will allow modification of the company name after the object is created.  
* **In `Stock.cpp`:**  
  * Allocate new memory for `companyName` based on the length of `newName`.  
  * Copy the contents of `newName` into the newly allocated memory using `strcpy`.  
* **In `main.cpp`:**  
  * Create a `Stock` object named `original` with some initial data.  
  * Create another `Stock` object named `copyOfOriginal` by passing `original` to the copy constructor.  
  * Call the `show()` method for both `original` and `copyOfOriginal` to verify that they match.  
  * Call the `setName` function on the `original` object to change its company name.  
  * Call the `show()` method for both `original` and `copyOfOriginal` again.  
  * Verify that the company name of `copyOfOriginal` remains unchanged, demonstrating that the copy constructor created an independent copy.  
* Save all files.  
* Build the solution.  
* Run `main.exe` from the terminal.  
* Take a screenshot of the code and output. Name it **`task3.jpg`**, and add it to **`StudentName_Lab8.doc`**.

### **Task 4: Implementing Overloaded Assignment Operator (Deep Assignment)**

* **In `Stock.h`:**  
  * **Declare** an overloaded assignment operator.  
  * This function should take a constant ref to the `Stock` as a parameter and return a ref of a `Stock`.  
* **In `Stock.cpp`:**  
  * **Implement** the `operator=` function:  
    * Begin by checking if the object on the left-hand side is the same as the object on the right-hand side. If they are identical, return the current object.  
    * If the objects are different, you must manage the `companyName` member. First, deallocate the memory that was previously allocated for the current object's `companyName`.  
    * Next, allocate new memory to store the `companyName` string from the `other` object. Ensure the allocated memory is large enough to hold the entire string.  
    * Copy the `companyName` string from the `other` object into the newly allocated memory. Also, copy the `shares` and `share_val` members.  
    * Finally, return a reference to the current `Stock` object to enable chained assignments.  
* **In `main.cpp`:**  
  * **Create** two Stocks objects `stockA` and `stockB` with different data.  
  * **Use** the overloaded assignment (`=`) operator to copy data from `stockA` to `stockB`.  
  * **Show** details to confirm deep copy by using the `setName` function.  
* Save all files.  
* Build the solution.  
* Run `task_deep_assignment.exe` from the terminal.  
* Take a screenshot of the code and output. Name it **`task4.jpg`**, and add it to **`StudentName_Lab8.doc`**.

