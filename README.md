# C/C++ Fundamentals: Structures, Pointers & Memory Management

---

## 1. Introduction to Structures

A **structure** (`struct`) is a composite data type that allows grouping variables of different types under a single name.
```c
struct Employee {
    int empID;        // 4 bytes
    float salary;     // 4 bytes
    char grade;       // 1 byte
};
```

### Key Points
* Combines heterogeneous data types
* Members stored in contiguous memory
* Access members using the dot (`.`) operator

---

## 2. Memory Allocation & Structure Padding

### Data Type Sizes
* `int` → 4 bytes
* `float` → 4 bytes  
* `char` → 1 byte
* `pointer` → 4/8 bytes (depends on system architecture)

### Understanding Padding
```c
struct Example {
    int x;      // 4 bytes
    char y;     // 1 byte
    float z;    // 4 bytes
};
```

**Expected Size:** 9 bytes  
**Actual Size:** 12 bytes (due to padding)

The compiler adds padding bytes to align data for efficient memory access. The total size becomes a multiple of the largest member's size.

---

## 3. Nested Structures

You can include one structure as a member of another structure.
```c
struct Address {
    char city[30];
    int pincode;
};

struct Person {
    char name[50];
    int age;
    struct Address addr;  // Nested structure
};
```

### Important Rules
* The nested structure must be defined **before** the parent structure
* Access nested members using multiple dot operators
```c
struct Person p1;
strcpy(p1.addr.city, "Mumbai");
p1.addr.pincode = 400001;
```

---

## 4. Structure Initialization

### Single Structure Initialization
```c
struct Employee emp = {101, 50000.50, 'A'};
```

### Nested Structure Initialization
```c
struct Person p = {"John Doe", 30, {"Delhi", 110001}};
```

### Rules
* Values must match the order of declaration
* Nested structures require nested braces `{}`
* Partial initialization is allowed (remaining members set to 0)

---

## 5. Accessing Structure Members

### Using Dot Operator (`.`)
```c
struct Employee emp;
emp.empID = 101;
emp.salary = 45000.75;
printf("ID: %d\n", emp.empID);
```

### Using Arrow Operator (`->`)
```c
struct Employee *ptr = &emp;
ptr->empID = 102;
printf("Salary: %.2f\n", ptr->salary);
```

**Note:** `ptr->member` is equivalent to `(*ptr).member`

---

## 6. The `sizeof` Operator
```c
printf("Size: %lu bytes\n", sizeof(struct Employee));
```

### Important
* Must include `struct` keyword (unless using `typedef`)
* Returns total memory including padding
```c
sizeof(struct Employee)  // ✅ Valid
sizeof(Employee)         // ❌ Error (without typedef)
```

---

## 7. Common Mistakes

### ❌ Invalid: Initializing Inside Structure Definition
```c
struct Student {
    int rollNo = 10;    // Error: not allowed
    char name[20];
};
```

### ✅ Valid: Initialize at Variable Declaration
```c
struct Student s1 = {10, "Alice"};
```

---

## 8. Structures with Pointers
```c
struct Data {
    char *str1;
    char *str2;
};

struct Container {
    char *label;
    struct Data info;
};
```

### Initialization with String Literals
```c
struct Container c = {"Main", {"Hello", "World"}};
```

**Note:** String literals are stored in read-only memory, and pointers store their addresses.

---

## 9. Array of Structures
```c
struct Book {
    char title[50];
    int pages;
    float price;
};

struct Book library[3] = {
    {"C Programming", 350, 299.99},
    {"Data Structures", 420, 399.50},
    {"Algorithms", 500, 450.00}
};
```

### Accessing Array Elements
```c
for(int i = 0; i < 3; i++) {
    printf("Book %d: %s\n", i+1, library[i].title);
}
```

---

## 10. Self-Referential Structures

Structures that contain a pointer to their own type. Essential for linked lists, trees, and graphs.
```c
struct Node {
    int data;
    struct Node *next;  // Pointer to same structure type
};
```

### Creating a Simple Linked List
```c
struct Node n1 = {10, NULL};
struct Node n2 = {20, NULL};
struct Node n3 = {30, NULL};

n1.next = &n2;
n2.next = &n3;
```

---

## 11. Pointer to Structures
```c
struct Node {
    int value;
    struct Node *link;
};

struct Node nodes[3] = {
    {100, &nodes[1]},
    {200, &nodes[2]},
    {300, &nodes[0]}
};

struct Node *ptr = nodes;
```

### Traversal Using Pointers
```c
for(int i = 0; i < 3; i++) {
    printf("Value: %d\n", ptr->value);
    ptr = ptr->link;
}
```

---

## 12. Arrays vs Pointers

| Feature | Array | Pointer |
|---------|-------|---------|
| Declaration | `int arr[5];` | `int *ptr;` |
| Memory | Fixed size | Can be reassigned |
| Modification | Cannot change base address | Can point anywhere |
| Size | `sizeof(arr)` gives total size | `sizeof(ptr)` gives pointer size |
```c
int numbers[5] = {1, 2, 3, 4, 5};
int *p = numbers;

printf("%lu\n", sizeof(numbers));  // 20 bytes (5 * 4)
printf("%lu\n", sizeof(p));        // 8 bytes (on 64-bit system)
```

---

## 13. Typedef with Structures

Simplify structure declarations using `typedef`.
```c
typedef struct {
    char name[30];
    int age;
} Person;

// Usage
Person p1 = {"Bob", 25};
```

### With Named Structure
```c
typedef struct Student {
    int id;
    float marks;
} Student;
```

---

## 14. Function Calls with Structures

### Call by Value
```c
void display(struct Employee emp) {
    emp.salary = 60000;  // Local change only
}
```

Changes made inside the function **do not affect** the original structure.

### Call by Reference (Pointer)
```c
void updateSalary(struct Employee *emp) {
    emp->salary = 70000;  // Modifies original
}
```

Changes made inside the function **affect** the original structure.
```c
struct Employee e1 = {101, 50000, 'B'};
updateSalary(&e1);  // Pass address
printf("%.2f\n", e1.salary);  // Output: 70000.00
```

---

## 15. Important Operators

### `*` (Dereference Operator)
```c
int x = 10;
int *p = &x;
printf("%d\n", *p);  // Output: 10 (value at address)
```

### `&` (Address-of Operator)
```c
int x = 10;
printf("%p\n", &x);  // Prints memory address of x
```

### `->` (Arrow Operator)
```c
struct Data d;
struct Data *ptr = &d;
ptr->value = 100;  // Equivalent to (*ptr).value = 100
```

### `++` and `--` (Increment/Decrement)
```c
int x = 5;
printf("%d\n", ++x);  // Pre-increment: prints 6
printf("%d\n", x++);  // Post-increment: prints 6, then becomes 7
```

---

## 16. Pointer Arithmetic
```c
int arr[3] = {10, 20, 30};
int *p = arr;

printf("%d\n", *p);      // 10
p++;
printf("%d\n", *p);      // 20
p += 1;
printf("%d\n", *p);      // 30
```

**Note:** `p++` moves to the next element based on the data type size (not just 1 byte).

---

## 17. Structure Size with Different Members
```c
struct Mixed {
    char a;       // 1 byte
    int b;        // 4 bytes
    char c;       // 1 byte
    float d;      // 4 bytes
};
```

**Logical size:** 10 bytes  
**Actual size:** 16 bytes (with padding for alignment)

To minimize padding, order members from largest to smallest:
```c
struct Optimized {
    float d;      // 4 bytes
    int b;        // 4 bytes
    char a;       // 1 byte
    char c;       // 1 byte
};  // Actual size: 12 bytes
```

---

## 18. String Pointers in Structures
```c
struct Info {
    char *country;
    char *capital;
};

struct Info india = {"India", "New Delhi"};

printf("Country: %s\n", india.country);
printf("Capital: %s\n", india.capital);
```

### Format Specifiers
* `%s` - String
* `%d` - Integer
* `%f` - Float
* `%c` - Character
* `%p` - Pointer address

---

## 19. Associativity and Precedence

Operators have different evaluation orders:

* **Unary operators** (`++`, `--`, `*`, `&`): **Right to Left**
* **Binary operators** (`+`, `-`, `*`, `/`): **Left to Right**
```c
int x = 5;
int y = ++x * 2;  // x becomes 6, then y = 6 * 2 = 12
```

---

## 20. Void Functions and Return Types
```c
void printData(struct Employee e) {
    printf("ID: %d, Salary: %.2f\n", e.empID, e.salary);
}
```

`void` indicates the function doesn't return a value. For returning structures:
```c
struct Employee createEmployee(int id, float sal) {
    struct Employee temp;
    temp.empID = id;
    temp.salary = sal;
    return temp;
}
```

---
