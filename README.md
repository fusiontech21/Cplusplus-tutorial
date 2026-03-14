# C++ — The Complete Guide (Actually Explained)

> *not just what the syntax is. why it exists, how it works under the hood, and when you'd actually use it. no skipping.*

---

## Table of Contents

1. [C++ vs C — what actually changed and why](#cpp-vs-c)
2. [Setting Up](#setting-up)
3. [Your First C++ Program — every line explained](#your-first-program)
4. [New Basics C++ adds over C](#new-basics)
5. [References — not pointers, different thing](#references)
6. [Classes and Objects — the full picture](#classes-and-objects)
7. [Constructors and Destructors — object lifecycle](#constructors-and-destructors)
8. [Inheritance — building on existing classes](#inheritance)
9. [Polymorphism and Virtual Functions — runtime behavior](#polymorphism)
10. [Operator Overloading — making your types feel native](#operator-overloading)
11. [Templates — write once, works for everything](#templates)
12. [The STL — the standard library you'll use daily](#the-stl)
13. [Smart Pointers — memory management without the pain](#smart-pointers)
14. [Move Semantics — why C++ is actually fast](#move-semantics)
15. [Lambda Functions — inline functions that capture context](#lambdas)
16. [Exception Handling — when things go wrong](#exceptions)
17. [Namespaces — organizing large codebases](#namespaces)
18. [Modern C++ — C++11 through C++23](#modern-cpp)
19. [File I/O in C++](#file-io)
20. [Common Pitfalls — the stuff that will get you](#pitfalls)
21. [Debugging C++](#debugging)
22. [Questions](#questions)
23. [Answers](#answers)

---

## C++ vs C

before writing a single line, you need to understand *why* C++ exists and what problem it was solving.

C is powerful but it has a fundamental problem at scale: as programs grow, keeping track of which functions operate on which data, who owns what memory, and how everything connects becomes a nightmare. C gives you functions and structs and that's basically it for organization. everything is manual.

Bjarne Stroustrup was working on his PhD thesis in 1979, writing a complex simulation program in C. the program got big enough that managing all the interconnected pieces became the main challenge — not the actual logic. he started adding features to C that would let the code organize itself better. in 1983 it became officially called C++.

the `++` is literally the C increment operator. "C, incremented". one step up from C.

**what C++ adds:**

**classes** — bundle data and the functions that work on that data together. instead of having a `Student` struct and a bunch of separate functions like `student_enroll()`, `student_get_gpa()` etc, the functions live *inside* the type. the data and behavior travel together.

**inheritance** — if a `Dog` is a kind of `Animal`, you can express that relationship in code. `Dog` inherits everything `Animal` has, then adds its own stuff on top. avoids rewriting the same code for every related type.

**templates** — write a container or algorithm once and have it work for any data type. `std::vector<int>` and `std::vector<string>` use the same template code, the compiler generates type-specific versions for you.

**RAII (Resource Acquisition Is Initialization)** — one of the most important ideas in C++. tie resource management (memory, files, locks) to object lifetime. when the object goes out of scope, the resource is automatically released. no more "remember to free this" scattered throughout your code.

**the STL** — a massive standard library of containers (vector, map, set), algorithms (sort, find, transform), and utilities that are production-quality and available everywhere.

**is it harder than C?** yes, significantly. there's just more surface area. but C++ codebases are often more maintainable than equivalent C code because the language helps you express structure. game engines, browsers, databases, operating systems — the most performance-critical software in the world is written in C++.

---

## Setting Up

### Compiler

```bash
g++ --version       # GCC's C++ compiler
clang++ --version   # Clang's C++ compiler
```

if you have `gcc` installed, `g++` is almost certainly already there.

**Linux:** `sudo apt install g++` if missing

**Mac:** `xcode-select --install` gives you `clang++`

**Windows:** WSL is the path of least resistance — full linux terminal inside windows, g++ included.

### Editor

use **Zed** — zed.dev. it's fast, it's written in Rust, it has real C++ language support, and it doesn't feel like enterprise software from 2012. open a `.cpp` file and it just works.

### Compiling

```bash
g++ hello.cpp -o hello            # basic
./hello                           # run

# what you should actually use during development:
g++ -Wall -Wextra -std=c++20 -g -fsanitize=address,undefined -o hello hello.cpp
```

**what each flag does:**
- `-Wall` — enables a big set of warnings. without this the compiler will silently let a lot of bugs through
- `-Wextra` — enables even more warnings on top of -Wall
- `-std=c++20` — use the C++20 standard. without specifying, you might get an old default and miss features
- `-g` — include debug information so your debugger can show line numbers
- `-fsanitize=address,undefined` — catches memory bugs and undefined behavior at runtime. slow but incredible for finding bugs

C++ files use `.cpp` extension. you'll sometimes see `.cc` or `.cxx` — all mean the same thing, `.cpp` is just most common.

---

## Your First C++ Program

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, world!" << std::endl;
    return 0;
}
```

let's go through every part of this.

### `#include <iostream>`

same preprocessor system as C — `#include` pastes the file contents at that location before compilation. `iostream` is the C++ standard input/output library. it gives you `std::cout` for output and `std::cin` for input.

why not `stdio.h` and `printf`? you *can* use printf in C++, it still works. but `iostream` is type-safe. `printf` takes a format string and raw arguments, and if the types don't match (`%d` but you pass a float), you get undefined behavior silently. `cout` uses the type system — the compiler knows the type of what you're printing and handles it correctly.

### `int main()`

same as C — execution starts at `main`, returns an int to the operating system (0 = success).

in C++ you can write `int main()` without `void` in the parameters. C++ and C treat empty parameter lists slightly differently — in C++ `int main()` means "takes no arguments" just like `int main(void)`.

### `std::cout << "Hello, world!" << std::endl`

this looks weird if you're coming from C. let's unpack it:

`std::cout` is an *object* — specifically an instance of `std::ostream`. it represents the standard output stream (your terminal).

`<<` is the *stream insertion operator*. it's actually the bitwise left-shift operator (`<<`) that's been overloaded to mean "insert this into the stream". this is operator overloading — you'll learn how to do this yourself later. right now just know that `<<` on an ostream means "send this data to the stream".

`std::endl` does two things: inserts a newline character, then *flushes* the stream (forces any buffered output to actually be written immediately). flushing has a cost, so most of the time just use `"\n"` instead:

```cpp
std::cout << "Hello\n";          // faster — just a newline, no flush
std::cout << "Hello" << std::endl; // adds newline AND flushes buffer
```

### `std::`

that prefix appears constantly. `std` is a *namespace* — a container for names. everything in the C++ standard library lives in the `std` namespace. `std::cout`, `std::string`, `std::vector` — they're all in `std`.

the `::` is the *scope resolution operator*. `std::cout` means "cout, from the std namespace".

if you're tired of typing `std::` everywhere:

```cpp
using namespace std;
// now you can write cout instead of std::cout
cout << "Hello\n";
```

this is fine for small programs and learning. in real projects or header files it's considered bad practice because you might accidentally shadow names from std. just something to know about.

---

## New Basics

before getting to classes, here are the fundamental improvements C++ makes to the language itself.

### bool is a proper type

in C you need `#include <stdbool.h>` for bool. in C++ it's built into the language:

```cpp
bool found = false;
bool is_valid = true;
bool result = (5 > 3);   // true

// still internally 1 and 0, but the type is distinct
// a function returning bool is clearer about intent than one returning int
```

### std::string — an actual string type

C strings are `char` arrays ending in `\0`. they work but they're painful: no built-in length, easy to overflow, manual memory management, no concatenation with `+`.

C++ has `std::string` in `<string>`. it handles memory automatically, supports operators, has a bunch of useful methods:

```cpp
#include <string>

std::string name = "Alice";
std::string greeting = "Hello, " + name + "!";  // concatenation with +
// "Hello, Alice!"

std::cout << greeting.length() << "\n";  // 13 — length of string
std::cout << greeting.size() << "\n";    // same as length()
std::cout << greeting[0] << "\n";        // 'H' — character access
std::cout << greeting.at(0) << "\n";     // same but throws if out of bounds

// find returns the index of the first match
// returns std::string::npos (a huge number) if not found
size_t pos = greeting.find("Alice");
if (pos != std::string::npos) {
    std::cout << "found at index " << pos << "\n";  // found at index 7
}

std::string sub = greeting.substr(7, 5);  // "Alice" — start index, length

// modifying
name += " Smith";       // name is now "Alice Smith"
name.append("!");       // "Alice Smith!"
name.insert(5, ",");    // insert at position 5 — "Alice, Smith!"
name.erase(5, 1);       // erase 1 char at position 5 — back to "Alice Smith!"
name.replace(6, 5, "Jones");  // replace "Smith" with "Jones"

// comparison — works with ==, <, > etc
if (name == "Alice Jones!") { ... }
```

`std::string` stores its data on the heap and handles all the memory for you. it copies, moves, grows, and shrinks automatically. you almost never need raw char arrays in C++.

one thing to know: `std::string` is *not* the same as a string literal. `"hello"` is a `const char*` (C-style literal). `std::string("hello")` or just `"hello"s` (with the `s` suffix from C++14) is a `std::string`. they convert to each other automatically most of the time, but the types are distinct.

### auto — type inference

`auto` tells the compiler to figure out the type from the initializer. the type is still fixed at compile time — C++ is still statically typed — you just don't have to write it:

```cpp
auto x = 42;           // int — compiler sees 42, knows it's int
auto y = 3.14;         // double — 3.14 without suffix is double
auto z = 3.14f;        // float — f suffix makes it float
auto s = std::string("hello");  // std::string
auto p = &x;           // int* — address of int is pointer to int

// where auto really shines — complex types you don't want to write out
std::vector<std::pair<std::string, int>> data;
auto it = data.begin();  // beats writing std::vector<std::pair<std::string,int>>::iterator
```

some people use `auto` everywhere. some people think it makes code less readable. the reasonable middle ground: use it when the type is obvious from context (like the iterator example above), write the type out explicitly when it's not obvious or when being explicit helps readability.

### Range-based for loop

iterating over a container is something you do constantly. the traditional for loop is verbose:

```cpp
std::vector<int> nums = {1, 2, 3, 4, 5};

// old way
for (int i = 0; i < nums.size(); i++) {
    std::cout << nums[i] << "\n";
}
```

C++11 added range-based for, which reads as "for each element in the container":

```cpp
// simple — copies each element
for (int n : nums) {
    std::cout << n << "\n";
}

// by reference — no copy, can modify elements
for (int& n : nums) {
    n *= 2;  // doubles each element in place
}

// const reference — no copy, can't modify (best for read-only)
for (const int& n : nums) {
    std::cout << n << "\n";
}

// with auto — let the compiler figure out the type
for (const auto& n : nums) {
    std::cout << n << "\n";
}
```

**why `const auto&` for the general case?** if you write `for (auto n : nums)` you're copying each element. for a vector of ints that's cheap, but if it's a vector of large objects (strings, custom classes) you're copying every single one unnecessarily. `const auto&` gives you a reference (no copy), and `const` makes it clear you're just reading.

### nullptr

in C, `NULL` is typically `#define NULL 0` — it's just an integer constant that represents a null pointer. this causes a weird problem:

```cpp
void foo(int x) { ... }
void foo(int* p) { ... }

foo(NULL);   // which overload? it's 0, so it calls foo(int) — probably not what you meant
foo(nullptr);  // definitely calls foo(int*), unambiguous
```

`nullptr` has its own type (`std::nullptr_t`) that only implicitly converts to pointer types. always use `nullptr` in C++. `NULL` is a C leftover.

### constexpr — compile-time constants and functions

`const` means the value can't change. `constexpr` means the value is known and evaluated *at compile time*:

```cpp
const int x = 5;          // const — can't change, but might be set at runtime
constexpr int y = 5;       // constexpr — guaranteed to be evaluated at compile time

constexpr int size = 100;
int arr[size];             // fine — array size must be a compile-time constant

// constexpr functions — evaluated at compile time when given compile-time inputs
constexpr int factorial(int n) {
    return n <= 1 ? 1 : n * factorial(n - 1);
}

constexpr int fact5 = factorial(5);  // computed at compile time — becomes 120 in the binary
// zero runtime cost
```

if you call a `constexpr` function with a runtime value, it just becomes a regular function call. it only gets compile-time evaluation when the inputs are known at compile time.

### Uniform Initialization with `{}`

C++11 introduced a consistent way to initialize everything using curly braces:

```cpp
int x{42};
double d{3.14};
std::string s{"hello"};
std::vector<int> v{1, 2, 3, 4, 5};

struct Point { int x, y; };
Point p{3, 4};
```

one significant benefit over `=` initialization: it prevents *narrowing conversions* — where a value gets silently truncated:

```cpp
int a = 3.7;    // silent truncation — a is 3, no warning by default
int b{3.7};     // COMPILE ERROR — 3.7 can't fit in an int without truncation

double d = 1000000;
float f{1000000};  // might warn — 1000000 might not be exactly representable in float
```

this matters because silent narrowing is a common source of bugs. curly brace initialization catches these at compile time.

---

## References

a reference is an alias — another name for an existing variable. once a reference is bound to a variable, using the reference is identical to using the original variable:

```cpp
int x = 42;
int& ref = x;   // ref is a reference to x — same memory location, different name

ref = 100;            // modifies x through the reference
std::cout << x;       // 100

ref = ref + 1;
std::cout << x;       // 101 — ref IS x, modifying ref modifies x
```

the `&` in the type declaration means "reference to". `int& ref` is "ref is a reference to an int". don't confuse this with the address-of operator `&x` which gives the memory address of x — same symbol, different context.

**key properties of references:**

**must be initialized when declared.** unlike pointers which can be null or uninitialized, references must bind to something when created and can never be null:

```cpp
int& ref;           // COMPILE ERROR — reference must be initialized
int* p;             // fine — uninitialized pointer (dangerous but legal)
int& ref = x;       // fine — bound to x
```

**can't be rebound.** once a reference is bound to a variable, it stays bound. you can't make it refer to a different variable later:

```cpp
int a = 1, b = 2;
int& ref = a;   // ref is bound to a
ref = b;        // this does NOT rebind ref to b — it copies b's value into a
// a is now 2, ref still refers to a
```

**no null references.** if you have a reference, it refers to a valid object. this is a safety guarantee pointers don't give you.

### Why References Exist — Function Parameters

C passes everything by value — functions get copies. this is fine for small types like int, but:
1. for large objects, copying is expensive
2. sometimes you want the function to modify the caller's variable

C's solution is pointers. C++'s cleaner solution is references:

```cpp
// C style — pass pointer, dereference everywhere
void double_it_c(int *p) {
    *p *= 2;      // dereference to access value
}
double_it_c(&x);  // caller must take address

// C++ style — pass reference, no dereferencing syntax
void double_it(int& n) {
    n *= 2;       // n IS x, just write it directly
}
double_it(x);     // caller doesn't need &, cleaner
```

both do the same thing under the hood. references are usually implemented as pointers internally — but the syntax is cleaner and the compiler enforces safety constraints (no null, no rebinding).

### const References — the most used parameter type

when you want to pass something to a function for reading (not modification), and it's a large type you don't want to copy:

```cpp
// BAD — copies the entire string every call, even just to print it
void print_name(std::string name) {
    std::cout << name << "\n";
}

// GOOD — reference, no copy, const guarantees we won't modify it
void print_name(const std::string& name) {
    std::cout << name << "\n";
}
```

the `const` in `const std::string&` is important — it tells both the caller ("your string won't be modified") and the compiler ("enforce that this function doesn't modify it"). if the function tries to modify `name`, it's a compile error.

**rule of thumb:** for function parameters:
- small, cheap types (`int`, `bool`, `char`, `float`, raw pointers) → pass by value
- anything larger → pass by `const&` for read-only, `&` if you need to modify it
- when in doubt → `const auto&`

### Return by Reference

you can also return references, but be careful:

```cpp
// SAFE — returning reference to something that outlives this function
int& get_element(std::vector<int>& v, int i) {
    return v[i];   // v lives in the caller, so v[i] is valid after return
}

int& elem = get_element(my_vec, 3);
elem = 99;   // modifies my_vec[3] in place

// DANGEROUS — returning reference to local variable
int& bad() {
    int local = 42;
    return local;   // local dies when function returns — dangling reference!
}
```

---

## Classes and Objects

a class is a blueprint. an object is an instance created from that blueprint.

the key insight behind classes is *encapsulation* — the idea that data and the functions that operate on that data should live together, and the internal details should be hidden from the outside. users of your class should interact through a clean interface, not directly poke at the internals.

### Your First Real Class

```cpp
#include <iostream>
#include <string>

class BankAccount {
// private section — only accessible from inside this class
private:
    std::string owner_name;
    double balance;
    int account_number;

// public section — the interface everyone can use
public:
    // constructor — called when object is created
    BankAccount(std::string name, int number, double initial_balance)
        : owner_name(name), account_number(number), balance(initial_balance) {
    }

    // methods — functions that belong to this class
    void deposit(double amount) {
        if (amount <= 0) {
            std::cout << "deposit amount must be positive\n";
            return;
        }
        balance += amount;
    }

    bool withdraw(double amount) {
        if (amount <= 0 || amount > balance) return false;
        balance -= amount;
        return true;
    }

    // getters — read-only access to private data
    // the const at the end means "this method doesn't modify the object"
    double get_balance() const { return balance; }
    std::string get_owner() const { return owner_name; }
    int get_account_number() const { return account_number; }

    void print_statement() const {
        std::cout << "Account #" << account_number
                  << " (" << owner_name << ")"
                  << " Balance: $" << balance << "\n";
    }
};

int main() {
    BankAccount acc("Alice", 1001, 500.0);

    acc.deposit(200.0);
    acc.withdraw(50.0);
    acc.print_statement();   // Account #1001 (Alice) Balance: $650.00

    // acc.balance = 999999;  // COMPILE ERROR — balance is private
    std::cout << acc.get_balance() << "\n";  // 650 — only through getter
}
```

**why private?** if `balance` is public, any code anywhere can do `acc.balance = -999` and put the account in an invalid state. making it private means the only way to change it is through `deposit` and `withdraw`, which have validation logic. you control what's possible.

### public / private / protected in detail

```cpp
class Example {
public:
    int pub;        // anyone can read and write

protected:
    int prot;       // this class AND classes that inherit from it can access

private:
    int priv;       // ONLY this class can access, not even subclasses
};
```

`protected` is the middle ground between public and private. it comes up with inheritance — a subclass needs access to some parent class internals, but you still don't want the outside world touching them.

**default access:** this is the only real difference between `class` and `struct` in C++:
- in `class`, everything is `private` by default
- in `struct`, everything is `public` by default

```cpp
struct Point {
    int x, y;   // public by default
};

class Point2 {
    int x, y;   // private by default — would need 'public:' to access
};
```

conventionally: use `struct` for simple data containers (like C structs, just holding data). use `class` when there's actual behavior and you want encapsulation.

### The const Keyword on Methods

when you put `const` after a method signature, you're making a promise: this method will not modify the object's state:

```cpp
class Circle {
    double radius;
public:
    Circle(double r) : radius(r) {}

    double area() const {        // const — won't modify anything
        return 3.14159 * radius * radius;
    }

    void set_radius(double r) {  // NOT const — modifies radius
        radius = r;
    }
};
```

why does this matter? two reasons:

1. if you have a `const Circle` (or a `const Circle&`), you can only call `const` methods on it. the compiler enforces it:

```cpp
const Circle c(5.0);
c.area();       // fine — area() is const
c.set_radius(3.0);  // COMPILE ERROR — can't call non-const method on const object
```

2. it communicates intent. a `const` method is a "read" operation. a non-const method is a "write" operation. this is part of your class's contract.

**rule:** mark every method that doesn't modify state as `const`. do it by default, remove `const` only when you need to modify something.

### this Pointer

inside any non-static method, `this` is a pointer to the current object — the object the method was called on:

```cpp
class Counter {
    int value;
public:
    Counter(int v) : value(v) {}

    void set_value(int value) {
        // 'value' here is the parameter, shadows the member variable
        this->value = value;  // this->value is the member, value is the parameter
    }

    // returning *this enables method chaining
    Counter& increment() {
        value++;
        return *this;   // dereference this to get the object, return a reference to it
    }

    Counter& add(int n) {
        value += n;
        return *this;
    }

    void print() const { std::cout << value << "\n"; }
};

Counter c(0);
c.increment().increment().add(5).increment();  // method chaining
c.print();   // 7
```

method chaining works because each method returns a reference to `*this` — the object itself. so `c.increment()` returns a reference to `c`, and you can immediately call another method on it.

### Static Members

a `static` member belongs to the *class*, not to any specific instance. all objects share the same static member:

```cpp
class Player {
public:
    std::string name;
    int score;

    static int total_players;   // shared by ALL Player objects
    static int next_id;

    int id;

    Player(std::string n) : name(n), score(0), id(next_id++) {
        total_players++;
    }

    ~Player() {
        total_players--;
    }

    static int get_total() { return total_players; }  // static method
};

// static members must be defined outside the class
int Player::total_players = 0;
int Player::next_id = 1;

Player p1("Alice");
Player p2("Bob");
std::cout << Player::total_players;   // 2 — accessed via class name
std::cout << Player::get_total();     // 2
std::cout << p1.id << " " << p2.id;  // 1 2 — each has unique id
```

static methods can only access static members — they have no `this` pointer (they're not called on an instance).

---

## Constructors and Destructors

### Constructors — Creating Objects

a constructor is a special method that runs automatically when an object is created. same name as the class, no return type:

```cpp
class Vec3 {
public:
    double x, y, z;

    // default constructor — no arguments
    Vec3() : x(0.0), y(0.0), z(0.0) {}

    // parameterized constructor
    Vec3(double x, double y, double z) : x(x), y(y), z(z) {}

    // single-value constructor — all components same
    explicit Vec3(double all) : x(all), y(all), z(all) {}
};

Vec3 zero;           // default constructor — (0, 0, 0)
Vec3 point(1, 2, 3); // parameterized — (1, 2, 3)
Vec3 ones(1.0);      // explicit single-value — (1, 1, 1)
Vec3 v{4, 5, 6};     // uniform initialization — (4, 5, 6)
```

### Member Initializer List — the right way to initialize

notice the `: x(0.0), y(0.0), z(0.0)` syntax — this is the *member initializer list*. it initializes members *before* the constructor body runs.

why does this matter? two reasons:

**performance:** without the initializer list, members are default-initialized first, then assigned in the constructor body. that's initialization plus assignment. with the initializer list, they're initialized directly — one step.

**necessity:** some members *can't* be assigned to, only initialized:
- `const` members (can't be reassigned after initialization)
- reference members (references must be bound when created)
- members with no default constructor (can't be default-initialized)

```cpp
class Thing {
    const int id;           // must be initialized, can't be assigned later
    int& ref;               // reference must be bound at creation
    std::string name;       // has a default constructor, so technically optional
                            // but initializer list is still better practice

public:
    // CORRECT — all initialized in initializer list
    Thing(int id, int& some_int, std::string name)
        : id(id), ref(some_int), name(std::move(name)) {}

    // WRONG — can't do this:
    // Thing(int id, int& some_int, std::string name) {
    //     this->id = id;   // ERROR — can't assign to const
    //     ref = some_int;  // ERROR — can't rebind a reference
    // }
};
```

**rule:** always use the member initializer list. it's always at least as good as body assignment, and sometimes required.

### The explicit Keyword

consider this:

```cpp
class Radius {
public:
    double value;
    Radius(double v) : value(v) {}
};

void draw_circle(Radius r) { ... }

draw_circle(5.0);   // works — 5.0 is implicitly converted to Radius(5.0)
```

that implicit conversion might be convenient, but it can also lead to accidental conversions that compile when they shouldn't:

```cpp
void scale(Radius r, double factor) { ... }
scale(5.0, 2.0);   // intended to scale by 2.0, but which arg is which?
                    // this compiles, but it's probably a bug
```

`explicit` prevents implicit conversions from single arguments:

```cpp
class Radius {
public:
    double value;
    explicit Radius(double v) : value(v) {}
};

draw_circle(5.0);           // COMPILE ERROR — implicit conversion blocked
draw_circle(Radius(5.0));   // explicit — clear and intentional
draw_circle(Radius{5.0});   // also fine
```

**rule:** mark single-argument constructors as `explicit` unless you specifically want the implicit conversion. it prevents subtle bugs.

### Destructors — When Objects Die

a destructor runs automatically when an object goes out of scope or is explicitly deleted. it's the cleanup method:

```cpp
class ManagedArray {
    int* data;
    size_t size;

public:
    ManagedArray(size_t n) : data(new int[n]), size(n) {
        std::cout << "created array of " << n << "\n";
    }

    ~ManagedArray() {           // destructor: ~ followed by class name
        delete[] data;
        std::cout << "freed array\n";
    }

    int& operator[](size_t i) { return data[i]; }
};

void example() {
    ManagedArray arr(10);   // "created array of 10"
    arr[0] = 42;
    // arr goes out of scope here
}   // "freed array" — destructor called automatically
```

this is the foundation of **RAII**. you get the resource in the constructor, you release it in the destructor, and the C++ object lifetime system guarantees cleanup happens. no "remember to call cleanup_array(arr)" — the language handles it.

RAII works for anything: memory, file handles, network connections, database connections, mutex locks. wrap the resource in a class with a constructor that acquires and a destructor that releases. this pattern is why C++ can be both high-performance AND relatively safe about resource management.

### The Rule of Five

when you manage a resource manually (raw pointers, file handles, etc.), you need to carefully define how copying and moving work. by default, the compiler generates these for you but the generated versions do shallow copies — which is wrong for types that own resources.

if you define any of these, define all five:

```cpp
class Buffer {
    int* data;
    size_t size;

public:
    //=== 1. Constructor ===
    Buffer(size_t n) : data(new int[n]), size(n) {}

    //=== 2. Destructor ===
    ~Buffer() { delete[] data; }

    //=== 3. Copy Constructor ===
    // called when: Buffer b2 = b1;  OR  Buffer b2(b1);  OR passing by value
    Buffer(const Buffer& other)
        : data(new int[other.size]), size(other.size) {
        std::copy(other.data, other.data + size, data);  // deep copy
    }

    //=== 4. Copy Assignment Operator ===
    // called when: b2 = b1; (both already exist)
    Buffer& operator=(const Buffer& other) {
        if (this == &other) return *this;   // self-assignment check: b = b

        delete[] data;                       // free existing resource
        size = other.size;
        data = new int[size];
        std::copy(other.data, other.data + size, data);
        return *this;
    }

    //=== 5a. Move Constructor ===
    // called when: Buffer b2 = std::move(b1);
    // "steal" the resource from the source instead of copying
    Buffer(Buffer&& other) noexcept
        : data(other.data), size(other.size) {
        other.data = nullptr;   // leave source in valid but empty state
        other.size = 0;
    }

    //=== 5b. Move Assignment Operator ===
    // called when: b2 = std::move(b1); (both already exist)
    Buffer& operator=(Buffer&& other) noexcept {
        if (this == &other) return *this;
        delete[] data;
        data = other.data;
        size = other.size;
        other.data = nullptr;
        other.size = 0;
        return *this;
    }
};
```

**why bother with all five?** consider what happens without them:

```cpp
Buffer a(10);    // a.data = [some memory]
Buffer b = a;   // compiler's default: b.data = a.data — SAME POINTER
                // now both a and b think they own the same memory
// when both destructors run: delete[] called twice on same pointer — crash
```

the copy constructor needs to allocate new memory and copy the contents (deep copy), not just copy the pointer (shallow copy).

### Rule of Zero — the modern approach

the Rule of Five is needed when you manage raw resources. the modern approach: don't manage raw resources. use `std::unique_ptr`, `std::shared_ptr`, `std::vector` etc., and let them handle the resource management. then the compiler-generated versions of all five are correct, and you don't write any of them:

```cpp
class ModernBuffer {
    std::vector<int> data;   // vector handles all the memory

public:
    ModernBuffer(size_t n) : data(n) {}
    // no destructor needed — vector's destructor handles it
    // no copy constructor needed — vector's copy constructor does deep copy
    // no copy assignment needed — vector's does the right thing
    // no move constructor needed — vector's move is efficient
    // no move assignment needed — vector's handles it
};
```

aim for Rule of Zero. only write the Rule of Five stuff when you genuinely need to manage a raw resource (low-level library code, custom allocators, wrapping a C API).

---

## Inheritance

inheritance expresses an "is-a" relationship. a `Dog` IS an `Animal`. a `SavingsAccount` IS a `BankAccount`. the derived class gets all the functionality of the base class, plus adds or overrides things specific to itself.

```cpp
class Animal {
protected:
    std::string name;
    int age;

public:
    Animal(std::string name, int age) : name(name), age(age) {}

    void breathe() {
        std::cout << name << " is breathing\n";
    }

    virtual void speak() {
        std::cout << name << " makes a sound\n";
    }

    virtual ~Animal() {}   // virtual destructor — explained in polymorphism section
};

// Dog inherits from Animal using 'public' inheritance
// (there's also protected and private inheritance, rarely used)
class Dog : public Animal {
    std::string breed;

public:
    // constructor — calls parent constructor first
    Dog(std::string name, int age, std::string breed)
        : Animal(name, age),   // call Animal's constructor, pass name and age up
          breed(breed) {}

    // override parent's speak
    void speak() override {
        std::cout << name << " says: woof!\n";
        // 'name' is accessible because it's protected in Animal
    }

    // Dog-specific method
    void fetch(const std::string& item) {
        std::cout << name << " fetches the " << item << "!\n";
    }
};

Dog rex("Rex", 3, "Husky");
rex.breathe();        // inherited from Animal — "Rex is breathing"
rex.speak();          // overridden — "Rex says: woof!"
rex.fetch("ball");    // Dog's own — "Rex fetches the ball!"
```

### What gets inherited

when you use `public` inheritance (most common):
- public members of the base → public in derived
- protected members of the base → protected in derived
- private members of the base → **not accessible** in derived (they exist, you just can't touch them)

private means private to that specific class. not even subclasses can access it directly. if a subclass needs access to something that should be hidden from the outside world, put it in `protected`.

### Calling Base Class Methods

from inside a derived class, you can explicitly call the base class version of a method using `Base::method()`:

```cpp
class LoudDog : public Dog {
public:
    LoudDog(std::string name, int age) : Dog(name, age, "Poodle") {}

    void speak() override {
        Dog::speak();       // call parent's speak first
        std::cout << "AND AGAIN: ";
        Dog::speak();
    }
};
```

### Multiple Inheritance

C++ lets a class inherit from multiple parents. this is more powerful and more complicated than single inheritance:

```cpp
class Flyable {
public:
    virtual void fly() { std::cout << "flying\n"; }
    virtual ~Flyable() {}
};

class Swimmable {
public:
    virtual void swim() { std::cout << "swimming\n"; }
    virtual ~Swimmable() {}
};

class Duck : public Flyable, public Swimmable {
public:
    void fly() override { std::cout << "duck flapping wings\n"; }
    void swim() override { std::cout << "duck paddling\n"; }
};

Duck d;
d.fly();    // duck flapping wings
d.swim();   // duck paddling
```

**the diamond problem:** what if two parent classes both inherit from the same grandparent? the derived class ends up with two copies of the grandparent. solution: virtual inheritance — but this is advanced and worth avoiding when possible by redesigning the hierarchy.

---

## Polymorphism

polymorphism means "many forms" — the same method call can do different things depending on the actual type of the object.

this is the payoff for inheritance. instead of writing `if (type == DOG) dog_speak() else if (type == CAT) cat_speak()`, you just call `animal.speak()` and the right thing happens automatically.

### How Virtual Functions Work — the vtable

when you mark a method as `virtual`, the compiler sets up a *virtual table* (vtable) — a table of function pointers — for that class. each object of a class with virtual functions contains a hidden pointer to its vtable.

when you call a virtual method through a pointer or reference to the base class:
1. the runtime looks up the vtable pointer in the object
2. finds the correct function pointer in the vtable
3. calls it

this lookup happens at runtime — that's why it's called *dynamic dispatch*. there's a tiny overhead (one pointer dereference), but it's negligible for almost everything.

```cpp
class Shape {
public:
    // pure virtual — no implementation, MUST be overridden
    // = 0 means "subclasses must provide this"
    virtual double area() const = 0;
    virtual double perimeter() const = 0;

    // regular virtual — has implementation, CAN be overridden
    virtual void print() const {
        std::cout << "Area: " << area() << ", Perimeter: " << perimeter() << "\n";
        // calling area() and perimeter() here will call the overridden versions
        // even though we're in Shape's method — dynamic dispatch
    }

    virtual ~Shape() {}   // always virtual destructor in base classes
};

// abstract class — has at least one pure virtual function
// can't instantiate Shape directly: Shape s; // COMPILE ERROR

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}

    double area() const override {
        return 3.14159265 * radius * radius;
    }

    double perimeter() const override {
        return 2 * 3.14159265 * radius;
    }
};

class Rectangle : public Shape {
    double w, h;
public:
    Rectangle(double w, double h) : w(w), h(h) {}

    double area() const override { return w * h; }
    double perimeter() const override { return 2 * (w + h); }
};

class Triangle : public Shape {
    double a, b, c;  // side lengths
public:
    Triangle(double a, double b, double c) : a(a), b(b), c(c) {}

    double perimeter() const override { return a + b + c; }

    double area() const override {
        double s = perimeter() / 2;  // semi-perimeter
        return std::sqrt(s * (s-a) * (s-b) * (s-c));  // Heron's formula
    }
};
```

### Using Polymorphism

```cpp
#include <vector>
#include <memory>

int main() {
    // store different shapes through base class pointer
    std::vector<std::unique_ptr<Shape>> shapes;
    shapes.push_back(std::make_unique<Circle>(5.0));
    shapes.push_back(std::make_unique<Rectangle>(3.0, 4.0));
    shapes.push_back(std::make_unique<Triangle>(3.0, 4.0, 5.0));

    double total_area = 0;
    for (const auto& shape : shapes) {
        shape->print();         // calls the right print for each type
        total_area += shape->area();  // calls the right area for each type
    }
    std::cout << "Total area: " << total_area << "\n";
    // shapes cleaned up automatically by unique_ptr
}
```

the vector stores `Shape*` pointers (wrapped in unique_ptr for safety). when you call `shape->area()`, the vtable lookup happens and the correct `Circle::area` or `Rectangle::area` or `Triangle::area` gets called — even though the pointer type is `Shape*`.

### Virtual Destructor — why it's non-negotiable

```cpp
class Base {
public:
    // NO virtual destructor
    ~Base() { std::cout << "Base destroyed\n"; }
};

class Derived : public Base {
    int* data;
public:
    Derived() : data(new int[100]) {}
    ~Derived() {
        delete[] data;
        std::cout << "Derived destroyed\n";
    }
};

Base* obj = new Derived();
delete obj;   // only calls ~Base(), NOT ~Derived()
              // data is LEAKED — 400 bytes lost
```

when you `delete` through a base class pointer and the destructor isn't virtual, only the base class destructor runs. the derived class destructor is skipped. if the derived class owns any resources, they leak.

fix: `virtual ~Base() {}` or `virtual ~Base() = default;`. now `delete obj` looks up the vtable, finds `~Derived()`, calls it, which then calls `~Base()` automatically. everything gets cleaned up.

**rule:** if a class has any virtual functions, give it a virtual destructor. if you intend for a class to be used as a base class, give it a virtual destructor.

### override and final

`override` explicitly marks a method as overriding a virtual function from the base class:

```cpp
class Animal {
    virtual void speak() {}
    virtual void move() {}
};

class Dog : public Animal {
    void speak() override {}    // correctly overrides Animal::speak
    void spek() override {}     // COMPILE ERROR — no 'spek' in Animal to override
                                // catches typos that would silently create new methods

    void move() {}              // no override — compiles, but if you accidentally
                                // mistype it, no error. always use override.
};
```

`final` prevents further overriding or inheritance:

```cpp
class Cat : public Animal {
    void speak() override final {}  // no subclass of Cat can override speak
};

class BigCat final : public Animal {  // can't inherit from BigCat
    void speak() override {}
};

class Lion : public BigCat {};  // COMPILE ERROR — BigCat is final
```

---

## Operator Overloading

in C++, operators (+, -, *, ==, [], <<, etc.) are just functions with special names. you can define what they mean for your own types.

this makes your types feel like first-class citizens in the language. a `Vec2` that supports `+` and `*` is much more natural to use than `vec2_add(a, b)`.

### Member vs Non-Member Operators

operators can be defined as class members or as free functions outside the class:

```cpp
class Vec2 {
public:
    double x, y;
    Vec2(double x = 0, double y = 0) : x(x), y(y) {}

    //--- Member operators ---

    // binary + as member: left operand is this, right is parameter
    Vec2 operator+(const Vec2& other) const {
        return Vec2(x + other.x, y + other.y);
    }

    Vec2 operator-(const Vec2& other) const {
        return Vec2(x - other.x, y - other.y);
    }

    // unary minus
    Vec2 operator-() const {
        return Vec2(-x, -y);
    }

    // compound assignment
    Vec2& operator+=(const Vec2& other) {
        x += other.x;
        y += other.y;
        return *this;   // return reference to self for chaining
    }

    // equality
    bool operator==(const Vec2& other) const {
        return x == other.x && y == other.y;
    }

    bool operator!=(const Vec2& other) const {
        return !(*this == other);   // reuse ==
    }

    // subscript operator — let v[0] get x, v[1] get y
    double& operator[](int i) {
        return i == 0 ? x : y;
    }

    double operator[](int i) const {   // const version for const objects
        return i == 0 ? x : y;
    }
};

//--- Non-member operators ---
// when the left operand isn't a Vec2 (e.g., scalar * Vec2)
// operator<< for output must be non-member (we don't own ostream)

Vec2 operator*(const Vec2& v, double scalar) {
    return Vec2(v.x * scalar, v.y * scalar);
}

Vec2 operator*(double scalar, const Vec2& v) {
    return v * scalar;   // reuse the above
}

// stream output — takes ostream as left operand
std::ostream& operator<<(std::ostream& os, const Vec2& v) {
    return os << "(" << v.x << ", " << v.y << ")";
}

// stream input
std::istream& operator>>(std::istream& is, Vec2& v) {
    return is >> v.x >> v.y;
}
```

now `Vec2` works naturally:

```cpp
Vec2 a(1, 2), b(3, 4);

Vec2 c = a + b;          // (4, 6)
Vec2 d = a * 3.0;        // (3, 6)
Vec2 e = 3.0 * a;        // (3, 6)
Vec2 f = -a;             // (-1, -2)
a += b;                  // a is now (4, 6)

std::cout << c << "\n";  // (4, 6) — our operator<<
std::cin >> a;           // reads two doubles into a.x and a.y

bool same = (c == d);    // false
```

### Function Call Operator ()

if you overload `operator()`, objects of your class become *callable* — they can be used like functions. these are called *functors* or *function objects*:

```cpp
class Multiplier {
    double factor;
public:
    Multiplier(double f) : factor(f) {}

    double operator()(double x) const {
        return x * factor;
    }
};

Multiplier triple(3.0);
std::cout << triple(5.0);   // 15.0 — calling the object like a function
std::cout << triple(10.0);  // 30.0

// useful with STL algorithms:
std::vector<double> values = {1, 2, 3, 4, 5};
std::transform(values.begin(), values.end(), values.begin(), Multiplier(2.0));
// values = {2, 4, 6, 8, 10}
```

### What Not to Overload

you *can* overload almost any operator but *should* only overload when it makes semantic sense:
- don't overload `+` to mean subtraction
- don't overload `&&` or `||` — you lose short-circuit evaluation
- don't overload `,` — it breaks comma-separated expressions
- `::`, `.`, `.*`, `sizeof`, `?:` cannot be overloaded at all

the rule: an overloaded operator should do what a user would *expect* it to do based on the operator's normal meaning.

---

## Templates

templates let you write code once and have it work for any type. the compiler generates the type-specific versions for you.

the key insight: if you write `max(int a, int b)` and `max(double a, double b)` and `max(string a, string b)` — they're all doing the same thing, just with different types. templates let you express that once:

### Function Templates

```cpp
template <typename T>
T max_val(T a, T b) {
    return a > b ? a : b;
}

// the compiler generates these automatically:
// int max_val(int a, int b) { return a > b ? a : b; }
// double max_val(double a, double b) { return a > b ? a : b; }
// etc.

max_val(3, 5)          // T deduced as int
max_val(3.14, 2.71)    // T deduced as double
max_val('a', 'z')      // T deduced as char
max_val(std::string("ab"), std::string("cd"))  // T deduced as std::string

// explicit type specification when deduction doesn't work
max_val<int>(3.14, 2);   // T = int, converts both to int first
```

### Class Templates

```cpp
template <typename T>
class DynamicArray {
    T* data;
    size_t size;
    size_t capacity;

    void grow() {
        capacity = capacity == 0 ? 1 : capacity * 2;
        T* new_data = new T[capacity];
        for (size_t i = 0; i < size; i++) {
            new_data[i] = std::move(data[i]);
        }
        delete[] data;
        data = new_data;
    }

public:
    DynamicArray() : data(nullptr), size(0), capacity(0) {}

    ~DynamicArray() { delete[] data; }

    void push_back(const T& val) {
        if (size == capacity) grow();
        data[size++] = val;
    }

    T& operator[](size_t i) { return data[i]; }
    const T& operator[](size_t i) const { return data[i]; }

    size_t get_size() const { return size; }
};

DynamicArray<int> ints;
ints.push_back(1);
ints.push_back(2);
ints.push_back(3);

DynamicArray<std::string> strings;
strings.push_back("hello");
strings.push_back("world");
```

### Multiple Template Parameters

```cpp
template <typename K, typename V>
class HashMap {
    // implementation...
public:
    V& operator[](const K& key);
    bool contains(const K& key) const;
};

HashMap<std::string, int> word_count;
HashMap<int, std::vector<int>> adjacency_list;
```

### Non-Type Template Parameters

templates can also take values, not just types:

```cpp
template <typename T, size_t N>
class FixedArray {
    T data[N];   // N known at compile time, so this is a stack array
public:
    T& operator[](size_t i) { return data[i]; }
    size_t size() const { return N; }
};

FixedArray<int, 10> arr;      // array of 10 ints, stack allocated
FixedArray<double, 3> vec3;   // array of 3 doubles

std::cout << arr.size();   // 10 — known at compile time
```

this is essentially what `std::array<T, N>` does.

### Template Specialization

override the template for a specific type when the general version doesn't work or isn't optimal:

```cpp
// general template
template <typename T>
void print(const T& val) {
    std::cout << val << "\n";
}

// specialization for bool — print "true"/"false" instead of 1/0
template <>
void print<bool>(const bool& val) {
    std::cout << (val ? "true" : "false") << "\n";
}

// specialization for const char* — handle C-strings
template <>
void print<const char*>(const char* const& val) {
    std::cout << "\"" << val << "\"\n";   // print with quotes
}

print(42);          // uses general
print(true);        // uses bool specialization — "true"
print("hello");     // uses const char* specialization — "hello"
```

### Concepts (C++20) — constrain templates

templates give terrible error messages when the type doesn't support what the template needs. before C++20, you'd get a wall of incomprehensible template errors. concepts fix this:

```cpp
#include <concepts>

// define what "Numeric" means
template <typename T>
concept Numeric = std::is_arithmetic_v<T>;   // must be an arithmetic type

// constrain the template
template <Numeric T>
T square(T x) { return x * x; }

square(5);        // fine — int is arithmetic
square(3.14);     // fine — double is arithmetic
square("hello");  // COMPILE ERROR — string doesn't satisfy Numeric
                  // error message: "constraints not satisfied" — much clearer

// more complex concept
template <typename T>
concept Printable = requires(T t) {
    { std::cout << t };  // must support insertion into ostream
};

template <Printable T>
void print(const T& val) {
    std::cout << val << "\n";
}
```

---

## The STL

the Standard Template Library. a massive collection of production-quality containers, algorithms, and utilities. understanding the STL is basically a superpower for writing C++.

### vector — the go-to dynamic array

`std::vector<T>` is a dynamically-sized array. it allocates heap memory, grows automatically when needed, and manages its own memory. it's contiguous in memory, so it's cache-friendly and fast.

```cpp
#include <vector>

std::vector<int> v;                        // empty vector
std::vector<int> v2(10);                   // 10 zeros
std::vector<int> v3(10, 5);               // 10 fives
std::vector<int> v4 = {1, 2, 3, 4, 5};   // initializer list

// adding elements
v.push_back(42);        // add to end — amortized O(1)
v.emplace_back(42);     // construct in-place at end — avoids copy, prefer this

// accessing
v[0]                    // no bounds check — undefined behavior if out of range
v.at(0)                 // bounds checked — throws std::out_of_range if invalid
v.front()               // first element
v.back()                // last element
v.data()                // raw pointer to underlying array

// size and capacity
v.size()                // number of elements currently in the vector
v.capacity()            // number of elements allocated (>= size)
v.empty()               // true if size == 0
v.reserve(100)          // pre-allocate space for 100 elements (no size change)
v.resize(50)            // change size to 50 (new elements zero-initialized)
v.shrink_to_fit()       // release excess capacity

// modifying
v.pop_back()            // remove last element
v.clear()               // remove all elements (doesn't release memory)
v.insert(v.begin() + 2, 99)   // insert 99 at index 2 — shifts everything right, O(n)
v.erase(v.begin() + 2)        // remove element at index 2 — shifts everything left, O(n)
v.erase(v.begin(), v.begin() + 3)  // remove elements 0, 1, 2

// iterating
for (int x : v) { }                          // range-based for, copies each element
for (int& x : v) { x *= 2; }                 // by reference, can modify
for (const int& x : v) { std::cout << x; }   // const reference, read-only
```

**how vector growth works:** when you push beyond capacity, vector allocates a new larger buffer (typically 2x the old capacity), moves all elements to the new buffer, frees the old one. this is expensive when it happens, but happens infrequently. amortized over many pushes, each push is O(1). if you know the final size in advance, `reserve()` before filling to avoid any reallocation.

### string — already covered, but a few extras

```cpp
// converting between string and numbers
std::string s = std::to_string(42);      // "42"
std::string f = std::to_string(3.14);    // "3.140000" — imprecise

int n = std::stoi("42");                 // string to int
long l = std::stol("100000");
double d = std::stod("3.14");
float f2 = std::stof("3.14");

// safer: strtol, strtod (from C) have better error handling
```

### array — fixed-size, stack-allocated, safe

```cpp
#include <array>

std::array<int, 5> arr = {1, 2, 3, 4, 5};

arr.size()       // 5 — always works, unlike raw C arrays
arr[0]           // 1 — no bounds check
arr.at(0)        // 1 — bounds checked
arr.front()      // 1
arr.back()       // 5
arr.fill(0)      // set all elements to 0

// works with all STL algorithms
std::sort(arr.begin(), arr.end());
int sum = std::accumulate(arr.begin(), arr.end(), 0);
```

use `std::array` instead of raw C arrays. you get the same performance (stack allocation, no dynamic memory) but with size tracking, bounds checking, and STL algorithm compatibility.

### map — sorted key-value store

`std::map<K, V>` stores key-value pairs sorted by key. implemented as a red-black tree. lookup, insertion, deletion are all O(log n).

```cpp
#include <map>

std::map<std::string, int> scores;

// insertion
scores["Alice"] = 95;                         // subscript — inserts if key doesn't exist
scores.insert({"Bob", 87});                   // insert pair
scores.emplace("Charlie", 92);               // construct in-place

// lookup
scores["Alice"]             // 95 — WARNING: inserts default value if key missing
scores.at("Alice")          // 95 — throws if key doesn't exist (safer)
scores.count("Alice")       // 1 if exists, 0 if not
scores.find("Alice")        // iterator to element, or scores.end() if not found

// checking existence
if (scores.find("Dave") != scores.end()) {   // old way
    std::cout << "Dave found\n";
}
if (scores.contains("Dave")) {   // C++20 — much cleaner
    std::cout << "Dave found\n";
}

// removing
scores.erase("Bob");
scores.erase(scores.find("Charlie"));  // erase by iterator

// iterating — comes out sorted alphabetically by key
for (const auto& [name, score] : scores) {   // structured bindings (C++17)
    std::cout << name << ": " << score << "\n";
}
// Alice: 95, Charlie: 92 (Bob was erased)

scores.size()     // number of entries
scores.empty()    // true if no entries
scores.clear()    // remove everything
```

**warning about subscript operator:** `scores["Dave"]` when "Dave" doesn't exist will *insert* "Dave" with a default value (0 for int). if you want to check existence without inserting, use `find()` or `contains()`.

### unordered_map — hash map, faster average lookup

`std::unordered_map<K, V>` is a hash table. average O(1) lookup/insert/delete (O(n) worst case with hash collisions). not sorted.

```cpp
#include <unordered_map>

std::unordered_map<std::string, int> word_freq;

// same API as map mostly
word_freq["hello"]++;
word_freq["world"]++;
word_freq["hello"]++;

std::cout << word_freq["hello"];   // 2

// when to use map vs unordered_map:
// - need sorted iteration? use map
// - just need fast lookup? use unordered_map
// - custom type as key? need to define std::hash for unordered_map, map just needs <
```

### set and unordered_set

like map/unordered_map but only keys, no values. use for "have I seen this before?" checks and duplicate removal:

```cpp
#include <set>
#include <unordered_set>

// set — sorted, unique, O(log n) operations
std::set<int> s = {5, 3, 1, 4, 2, 3, 1};  // duplicates removed automatically
// s = {1, 2, 3, 4, 5}

s.insert(6);
s.erase(3);
s.count(5)        // 1 (exists) or 0 (doesn't)
s.contains(5)     // C++20, cleaner
s.find(5)         // iterator or s.end()

for (int x : s) std::cout << x << " ";  // 1 2 4 5 6 — always sorted

// unordered_set — hash-based, unsorted, O(1) average
std::unordered_set<std::string> seen;
seen.insert("hello");
seen.insert("world");
seen.insert("hello");    // ignored, already there
seen.size()              // 2

// duplicate removal from vector:
std::vector<int> v = {3, 1, 4, 1, 5, 9, 2, 6, 5};
std::unordered_set<int> unique(v.begin(), v.end());
std::vector<int> deduped(unique.begin(), unique.end());
```

### queue, stack, deque

```cpp
#include <queue>
#include <stack>
#include <deque>

// queue — FIFO (first in, first out)
std::queue<int> q;
q.push(1); q.push(2); q.push(3);
q.front()    // 1 — peek at front without removing
q.back()     // 3 — peek at back
q.pop()      // remove front (returns void)
q.size()     // 2

// stack — LIFO (last in, first out)
std::stack<int> stk;
stk.push(1); stk.push(2); stk.push(3);
stk.top()    // 3 — peek at top
stk.pop()    // remove top (returns void)
stk.size()   // 2

// deque — double-ended queue, fast insert/remove at both ends
std::deque<int> dq;
dq.push_back(1);
dq.push_front(0);    // add to front — O(1), unlike vector
dq.push_back(2);
// dq = {0, 1, 2}
dq.pop_front();      // O(1) remove from front
dq[0]               // random access, O(1)

// priority_queue — max-heap by default
std::priority_queue<int> pq;
pq.push(3); pq.push(1); pq.push(4); pq.push(1); pq.push(5);
pq.top()     // 5 — always the maximum element
pq.pop()     // remove maximum
// min-heap:
std::priority_queue<int, std::vector<int>, std::greater<int>> min_pq;
```

### Algorithms — the real power of STL

`<algorithm>` and `<numeric>` have dozens of algorithms that work on any range (begin/end pair). they work with vectors, arrays, maps, your own containers — anything with iterators.

```cpp
#include <algorithm>
#include <numeric>

std::vector<int> v = {5, 2, 8, 1, 9, 3, 7, 4, 6};

//--- Sorting ---
std::sort(v.begin(), v.end());                          // ascending
std::sort(v.begin(), v.end(), std::greater<int>());     // descending
std::sort(v.begin(), v.end(), [](int a, int b) {        // custom comparator
    return a % 2 < b % 2;  // evens before odds
});
std::stable_sort(v.begin(), v.end());  // preserves order of equal elements

//--- Searching ---
auto it = std::find(v.begin(), v.end(), 5);         // linear search
bool found = (it != v.end());

// binary search on sorted range:
bool has_5 = std::binary_search(v.begin(), v.end(), 5);
auto lower = std::lower_bound(v.begin(), v.end(), 5);  // first >= 5
auto upper = std::upper_bound(v.begin(), v.end(), 5);  // first > 5

//--- Counting ---
int count = std::count(v.begin(), v.end(), 5);
int evens = std::count_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; });

//--- Transforming ---
std::vector<int> doubled(v.size());
std::transform(v.begin(), v.end(), doubled.begin(), [](int x) { return x * 2; });

// in-place transform:
std::transform(v.begin(), v.end(), v.begin(), [](int x) { return x * 2; });

//--- Accumulating ---
int sum = std::accumulate(v.begin(), v.end(), 0);          // sum
int product = std::accumulate(v.begin(), v.end(), 1, std::multiplies<int>());

//--- Min/Max ---
int mx = *std::max_element(v.begin(), v.end());
int mn = *std::min_element(v.begin(), v.end());
auto [lo, hi] = std::minmax_element(v.begin(), v.end());  // both at once (C++17)

//--- Removing ---
// erase-remove idiom — remove elements matching condition
v.erase(std::remove(v.begin(), v.end(), 5), v.end());  // remove all 5s
v.erase(std::remove_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; }), v.end());
// why the weird two-call pattern? remove shifts elements but doesn't resize the vector.
// erase then removes the leftover elements at the end.

//--- Reversing ---
std::reverse(v.begin(), v.end());

//--- Filling ---
std::fill(v.begin(), v.end(), 0);               // set all to 0
std::iota(v.begin(), v.end(), 1);               // fill with 1, 2, 3, 4, ...

//--- Checking conditions ---
bool all_pos = std::all_of(v.begin(), v.end(), [](int x) { return x > 0; });
bool any_neg = std::any_of(v.begin(), v.end(), [](int x) { return x < 0; });
bool none_zero = std::none_of(v.begin(), v.end(), [](int x) { return x == 0; });

//--- Copying ---
std::copy(v.begin(), v.end(), dest.begin());
std::copy_if(v.begin(), v.end(), back_inserter(dest), [](int x) { return x > 5; });
```

### Iterators — how algorithms connect to containers

every STL container provides iterators — objects that point to elements and can be advanced. algorithms take pairs of iterators (begin, end) and work on the range between them.

```cpp
std::vector<int> v = {1, 2, 3, 4, 5};

auto begin = v.begin();   // iterator to first element
auto end = v.end();       // iterator to ONE PAST the last element

// iterators behave like pointers:
*begin          // 1 — dereference
++begin;        // advance to next element
*begin          // 2

// the half-open range [begin, end) is conventional in C++
// begin points to first element
// end points past the last — never dereference end

// iterator categories determine what operations work:
// - InputIterator: forward, single-pass (istream_iterator)
// - ForwardIterator: forward, multi-pass
// - BidirectionalIterator: forward and backward (list, map)
// - RandomAccessIterator: jump to any position (vector, array, deque)

std::vector<int>::iterator it = v.begin();
it + 3      // jump 3 forward — works on random access iterators
*(it + 3)   // element at index 3

// reverse iterators
auto rbegin = v.rbegin();   // iterator to last element
auto rend = v.rend();       // iterator to before the first element
for (auto it = v.rbegin(); it != v.rend(); ++it) {
    std::cout << *it << " ";  // 5 4 3 2 1
}
```

---

## Smart Pointers

raw `new`/`delete` is the main source of memory bugs in C++. smart pointers are wrapper classes that manage the lifetime of heap-allocated objects. when the smart pointer is destroyed, it automatically deletes the object. RAII applied to memory.

### unique_ptr — sole ownership

`std::unique_ptr<T>` owns its object exclusively. when the unique_ptr is destroyed (goes out of scope, or is explicitly reset), the object is deleted. only one unique_ptr can own an object at a time.

```cpp
#include <memory>

// always use make_unique instead of calling new directly
auto p = std::make_unique<int>(42);
std::cout << *p << "\n";   // 42 — dereference like a pointer

// use -> for member access on objects
auto dog = std::make_unique<Dog>("Rex", 3, "Husky");
dog->bark();

// p is deleted automatically when it goes out of scope
// NO delete statement needed

// can't copy unique_ptr — would create two owners
auto p2 = p;              // COMPILE ERROR
auto p2 = std::move(p);   // OK — transfer ownership. p is now null.
std::cout << (p == nullptr);  // true — p no longer owns the object
std::cout << *p2;         // 42 — p2 owns it now

// releasing ownership (returns raw pointer, unique_ptr becomes null)
int* raw = p2.release();
delete raw;   // now you own it manually

// replacing what's owned
p2.reset(new int(99));    // delete old object, own new one
p2.reset();               // delete object, p2 becomes null

// getting raw pointer without releasing ownership
int* raw_view = p2.get();  // don't delete this, p2 still owns it
```

### shared_ptr — shared ownership

`std::shared_ptr<T>` uses reference counting. multiple shared_ptrs can own the same object. the object is deleted when the last shared_ptr owning it is destroyed.

```cpp
auto sp1 = std::make_shared<int>(42);
std::cout << sp1.use_count();  // 1 — one owner

{
    auto sp2 = sp1;              // copy — both own the object
    std::cout << sp1.use_count();  // 2
    auto sp3 = sp1;
    std::cout << sp1.use_count();  // 3
}   // sp2 and sp3 destroyed — count goes back to 1

std::cout << sp1.use_count();  // 1
// object deleted when sp1 goes out of scope
```

**shared_ptr has overhead.** the reference count is atomic (thread-safe), so incrementing/decrementing it involves atomic operations. there's also the control block allocation. this is usually negligible but worth knowing.

**the biggest pitfall — circular references:**

```cpp
struct Node {
    std::shared_ptr<Node> next;   // strong reference
};

auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b;   // a owns b
b->next = a;   // b owns a — circular!

// when a and b go out of scope:
// a's use_count = 1 (still referenced by b->next), not deleted
// b's use_count = 1 (still referenced by a->next), not deleted
// MEMORY LEAK — neither ever gets deleted
```

fix with weak_ptr:

### weak_ptr — non-owning observer

`std::weak_ptr<T>` observes an object owned by shared_ptr without participating in ownership. it doesn't affect the reference count.

```cpp
struct Node {
    std::shared_ptr<Node> next;    // owns next node
    std::weak_ptr<Node> prev;     // observes prev node without owning it
};

auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b;         // a owns b (strong)
b->prev = a;         // b observes a (weak — no ownership, breaks cycle)

// using a weak_ptr:
// must "lock" it to get a shared_ptr — checks if the object still exists
if (auto strong = b->prev.lock()) {
    // object still alive, strong is a shared_ptr
    std::cout << "prev node exists\n";
} else {
    // object was deleted
    std::cout << "prev node gone\n";
}
```

### When to Use Which

**`unique_ptr` — your default.** single owner, zero overhead over raw pointer, perfect for:
- local objects that own heap memory
- factory functions that return newly created objects
- data structure nodes (tree nodes, linked list nodes)

**`shared_ptr` — when truly multiple owners.** when an object genuinely needs to outlive any one specific owner:
- shared resources in multi-threaded code
- objects referenced from multiple data structures
- callbacks that might outlive the object that created them

**`weak_ptr` — to break cycles or observe without owning:**
- back-pointers in parent/child relationships
- cache implementations (object removed from cache doesn't prevent deletion)
- observer patterns

**raw pointers — for non-owning access to something managed elsewhere:**
```cpp
void process(const Widget* w) {   // non-owning, just reading
    w->do_something();
}

// call with:
auto w = std::make_unique<Widget>();
process(w.get());   // .get() gives raw pointer without transferring ownership
```

---

## Move Semantics

this is one of C++'s most impactful features. it separates the language from being just "C with classes" to being genuinely high-performance.

### The Problem — unnecessary copying

imagine returning a vector of a million ints from a function:

```cpp
std::vector<int> build_data() {
    std::vector<int> result;
    for (int i = 0; i < 1000000; i++) result.push_back(i);
    return result;
}

std::vector<int> data = build_data();
```

naively, this would:
1. build `result` inside `build_data` — 1M ints on the heap
2. copy all 1M ints to `data` — another heap allocation + copying 4MB of data
3. destroy `result`

that's wasteful. `result` was a temporary that was about to be destroyed. instead of copying it, we could just *steal* its internal buffer.

### lvalue vs rvalue — where move semantics come from

an **lvalue** (left-value) is something with an identity — a name, an address. it persists:
```cpp
int x = 5;    // x is an lvalue
std::string s = "hello";  // s is an lvalue
```

an **rvalue** (right-value) is a temporary — it doesn't have a persistent address. it's about to be destroyed:
```cpp
5               // rvalue — just a temporary value
std::string("hello")   // rvalue — temporary string
x + 1           // rvalue — result of expression, temporary
```

C++11 introduced **rvalue references** (`T&&`) — references that can only bind to rvalues (temporaries). this lets you write code that triggers only for temporaries, where you can "steal" resources:

```cpp
class Buffer {
    int* data;
    size_t size;

public:
    Buffer(size_t n) : data(new int[n]), size(n) {}

    // copy constructor — called for lvalues (persistent objects)
    // must allocate new memory and copy
    Buffer(const Buffer& other)
        : data(new int[other.size]), size(other.size) {
        std::copy(other.data, other.data + size, data);
        std::cout << "copied\n";
    }

    // move constructor — called for rvalues (temporaries)
    // steal the data instead of copying
    Buffer(Buffer&& other) noexcept
        : data(other.data), size(other.size) {
        other.data = nullptr;   // leave source in valid empty state
        other.size = 0;
        std::cout << "moved\n";
    }

    ~Buffer() { delete[] data; }
};

Buffer make_buffer(size_t n) {
    Buffer b(n);
    return b;   // b is about to be destroyed — compiler uses move constructor
}

Buffer b1 = make_buffer(1000);  // "moved" — no copy, just pointer transfer
Buffer b2 = b1;                 // "copied" — b1 still needs to exist, must copy
Buffer b3 = std::move(b1);     // "moved" — explicitly saying "steal b1"
// b1 is now in a "valid but unspecified state" — don't use it
```

### std::move — what it actually does

`std::move` is just a cast. it casts an lvalue to an rvalue reference, telling the compiler "treat this as a temporary, you can steal from it":

```cpp
std::vector<int> v = {1, 2, 3, 4, 5};

// v is an lvalue — copy would happen
std::vector<int> v2 = v;           // copy
std::cout << v.size();  // 5 — v still intact

// std::move makes v look like an rvalue — move happens
std::vector<int> v3 = std::move(v);  // move — v's buffer stolen
std::cout << v.size();  // 0 — v is now empty (valid but unspecified)
```

after `std::move`, you shouldn't use the moved-from object (except to reassign it or destroy it). it's in a valid but unspecified state.

### Return Value Optimization (RVO)

in practice, the compiler is often smarter than this. when you return a local variable by value, the compiler can construct it directly in the caller's memory — no copy, no move, just build it in the right place. this is called RVO (Return Value Optimization) or NRVO:

```cpp
std::vector<int> make_data() {
    std::vector<int> result;   // built directly in caller's memory by the compiler
    // fill result...
    return result;             // no copy, no move — NRVO eliminates it entirely
}
```

modern compilers are very aggressive about this. in C++17, RVO is mandatory in many cases. the point: just return objects by value from functions. trust the compiler.

### noexcept on Move Operations

if your move constructor or move assignment might throw an exception, the compiler can't always use it (some STL operations need the guarantee that moving won't fail). marking them `noexcept` allows the STL to use them aggressively:

```cpp
Buffer(Buffer&& other) noexcept {   // noexcept — guaranteed no exception
    // std::vector and friends will prefer move over copy for noexcept moves
}
```

---

## Lambda Functions

lambdas are anonymous functions defined inline. they're especially powerful combined with STL algorithms.

### Syntax Breakdown

```cpp
// full syntax:
// [capture list](parameters) -> return_type { body }

auto greet = [](std::string name) -> std::string {
    return "Hello, " + name + "!";
};

std::cout << greet("Alice");  // "Hello, Alice!"

// return type can usually be inferred:
auto add = [](int a, int b) { return a + b; };

// immediately invoked lambda:
int result = [](int x) { return x * x; }(5);   // 25
```

### Capture Lists — accessing surrounding scope

lambdas can use variables from the surrounding scope. the capture list controls how:

```cpp
int x = 10, y = 20;

// capture nothing
auto f1 = []() { return 42; };

// capture x by value — lambda gets a copy of x's current value
auto f2 = [x]() { return x; };
x = 999;
f2();    // still returns 10 — captured the value at lambda creation time

// capture x by reference — lambda accesses x directly
auto f3 = [&x]() { return x; };
x = 999;
f3();    // returns 999 — accessing x by reference

// capture all local variables by value
auto f4 = [=]() { return x + y; };

// capture all by reference
auto f5 = [&]() { x = 100; y = 200; };  // can modify x and y in the enclosing scope

// mix: capture x by value, y by reference
auto f6 = [x, &y]() { y = x * 2; };

// capture this (for lambdas inside class methods)
auto f7 = [this]() { member_function(); };

// C++14: capture with initialization
auto f8 = [z = x + y]() { return z; };  // z = 30, computed once at lambda creation
```

**warning about `[&]`:** if the lambda outlives the captured variables, you have dangling references. this is especially dangerous with async operations or callbacks that execute after the current scope ends.

### Mutable Lambdas

by default, lambdas captured by value are `const` — you can't modify the copy. use `mutable` to allow it:

```cpp
int counter = 0;

auto increment = [counter]() mutable {
    counter++;   // modifies the lambda's own copy, not the outer counter
    return counter;
};

increment();  // returns 1
increment();  // returns 2
counter;      // still 0 — outer counter unaffected

// vs capture by reference:
auto increment2 = [&counter]() { counter++; };
increment2();
counter;    // 1 — outer counter modified
```

### Lambdas with STL Algorithms — where they shine

```cpp
std::vector<int> nums = {5, 2, 8, 1, 9, 3, 7, 4, 6};

// sort by absolute distance from 5
std::sort(nums.begin(), nums.end(), [](int a, int b) {
    return std::abs(a - 5) < std::abs(b - 5);
});

// count elements that satisfy a condition
int count_large = std::count_if(nums.begin(), nums.end(),
    [](int n) { return n > 5; });

// find first element satisfying condition
auto it = std::find_if(nums.begin(), nums.end(),
    [](int n) { return n % 2 == 0 && n > 4; });

// transform each element
std::transform(nums.begin(), nums.end(), nums.begin(),
    [](int n) { return n * n; });

// filter — remove elements not satisfying condition
nums.erase(
    std::remove_if(nums.begin(), nums.end(), [](int n) { return n < 20; }),
    nums.end()
);

// for_each
std::for_each(nums.begin(), nums.end(), [](int& n) { n += 1; });

// accumulate with custom operation
int product = std::accumulate(nums.begin(), nums.end(), 1,
    [](int acc, int n) { return acc * n; });
```

### Generic Lambdas (C++14)

```cpp
// auto parameter — the lambda works for any type
auto print = [](const auto& x) {
    std::cout << x << "\n";
};

print(42);
print("hello");
print(3.14);
print(std::vector<int>{1, 2, 3});  // if vector has << defined
```

### Storing Lambdas — std::function

lambdas can be stored in `std::function<ReturnType(ParamTypes...)>`:

```cpp
#include <functional>

std::function<int(int, int)> op;

op = [](int a, int b) { return a + b; };
std::cout << op(3, 4);  // 7

op = [](int a, int b) { return a * b; };
std::cout << op(3, 4);  // 12

// useful for callbacks stored in classes or containers:
std::vector<std::function<void()>> callbacks;
callbacks.push_back([]() { std::cout << "hello\n"; });
callbacks.push_back([]() { std::cout << "world\n"; });

for (auto& cb : callbacks) cb();
```

`std::function` has overhead (type erasure, heap allocation for large captures). if performance is critical, prefer templates with function pointers or auto parameters.

---

## Exception Handling

C++ has a proper exception mechanism. when something goes wrong, you `throw` an exception object. it unwinds the call stack looking for a matching `catch` block. any RAII objects along the way get properly destroyed (destructors called).

### Basic try / catch / throw

```cpp
#include <stdexcept>
#include <iostream>

double safe_divide(double a, double b) {
    if (b == 0.0) {
        throw std::invalid_argument("cannot divide by zero");
        // execution stops here, jumps to nearest matching catch
    }
    return a / b;
}

int main() {
    try {
        double r1 = safe_divide(10.0, 2.0);   // fine — 5.0
        std::cout << r1 << "\n";

        double r2 = safe_divide(10.0, 0.0);   // throws
        std::cout << r2 << "\n";              // never reached
    }
    catch (const std::invalid_argument& e) {
        std::cerr << "Invalid argument: " << e.what() << "\n";
    }
    catch (const std::exception& e) {   // catches any standard exception
        std::cerr << "Exception: " << e.what() << "\n";
    }
    catch (...) {   // catches anything — last resort
        std::cerr << "Unknown exception\n";
    }

    std::cout << "program continues\n";  // execution resumes here after catch
}
```

### Standard Exception Hierarchy

all standard exceptions inherit from `std::exception`:

```
std::exception
├── std::logic_error          — programming mistakes (should be impossible at runtime)
│   ├── std::invalid_argument — bad argument value
│   ├── std::out_of_range     — index/value out of range
│   ├── std::length_error     — exceeds max allowed length
│   └── std::domain_error     — math domain error
├── std::runtime_error        — errors that can only be detected at runtime
│   ├── std::overflow_error
│   ├── std::underflow_error
│   └── std::range_error
├── std::bad_alloc            — new failed to allocate
├── std::bad_cast             — dynamic_cast failed
└── std::bad_typeid
```

```cpp
throw std::out_of_range("index 42 is out of range for size 10");
throw std::runtime_error("network connection refused");
throw std::logic_error("this code path should be unreachable");
```

### Custom Exceptions

inherit from `std::exception` or one of its subclasses:

```cpp
class DatabaseError : public std::runtime_error {
    int error_code;
    std::string query;

public:
    DatabaseError(const std::string& message, int code, const std::string& q)
        : std::runtime_error(message), error_code(code), query(q) {}

    int get_code() const { return error_code; }
    const std::string& get_query() const { return query; }
};

try {
    throw DatabaseError("connection timeout", 503, "SELECT * FROM users");
}
catch (const DatabaseError& e) {
    std::cerr << "DB Error " << e.get_code() << ": " << e.what() << "\n";
    std::cerr << "Query was: " << e.get_query() << "\n";
}
catch (const std::runtime_error& e) {
    // also catches DatabaseError since it inherits from runtime_error
}
```

### Exception Safety — the guarantees

there are four levels of exception safety:

**No guarantee:** the operation might leave things in an inconsistent state if it throws.

**Basic guarantee:** if an exception is thrown, the program is in a valid (but possibly different) state. no leaks. the weakest acceptable level.

**Strong guarantee:** if an exception is thrown, the operation has no effect — it's as if it never started. transaction semantics. copy-and-swap is a common technique:

```cpp
// strong guarantee for assignment:
Buffer& Buffer::operator=(Buffer other) {  // pass by value — copy happens here
    // if the copy throws, this function was never called
    // if we got here, the copy succeeded
    swap(*this, other);   // swap can't throw
    return *this;
    // 'other' is destroyed with the old data
}
```

**No-throw guarantee:** the operation never throws. marked with `noexcept`. destructors, swap operations, and move operations should be `noexcept`:

```cpp
Buffer(Buffer&& other) noexcept { ... }    // guaranteed no-throw
void swap(Buffer& a, Buffer& b) noexcept { ... }
~Buffer() noexcept { delete[] data; }      // destructors are noexcept by default
```

### When to Use Exceptions vs Return Codes

**Use exceptions for:**
- errors that are genuinely unexpected (file not found when the file was expected to exist, memory exhaustion)
- errors that would be painful to propagate through many layers of code (the "deep call stack" problem)
- constructors (they can't return values)
- errors in operator overloads

**Use return codes/std::optional for:**
- expected failure modes (user enters invalid input — that's *expected*, not exceptional)
- performance-critical code where exception overhead matters
- C-compatible APIs
- when "not found" is a normal valid outcome

---

## Namespaces

namespaces group names to prevent collisions. as codebases grow, you inevitably end up with two different pieces of code that want to use the same name for different things. namespaces solve this.

```cpp
namespace physics {
    const double G = 6.674e-11;   // gravitational constant
    const double c = 3e8;         // speed of light

    struct Vector3 {
        double x, y, z;
    };

    double kinetic_energy(double mass, double velocity) {
        return 0.5 * mass * velocity * velocity;
    }

    namespace units {   // nested namespace
        void convert_to_metric() { ... }
    }
}

namespace graphics {
    struct Vector3 {    // different Vector3 — no conflict because different namespace
        float r, g, b;  // this one's a color vector
    };

    void draw(const Vector3& color) { ... }
}

// using them:
physics::Vector3 velocity{1.0, 2.0, 3.0};
graphics::Vector3 red{1.0f, 0.0f, 0.0f};

double G = physics::G;
physics::units::convert_to_metric();

// C++17 nested namespace shorthand:
namespace physics::units {   // instead of namespace physics { namespace units {
    void convert() { ... }
}
```

### using declarations

```cpp
// bring one specific name into current scope
using physics::G;
double result = G * mass1 * mass2;   // no prefix needed

// bring everything from a namespace into scope
using namespace physics;
double ke = kinetic_energy(10.0, 5.0);   // no prefix
// CAREFUL: this can cause conflicts if names overlap

// inside function — scoped, less dangerous
void calculate() {
    using namespace physics;
    // physics names available here without prefix
}
// after the function, 'using' no longer applies
```

### Anonymous namespaces

variables and functions in an anonymous namespace are local to the current file — can't be accessed from other files. the C++ equivalent of `static` functions/globals in C:

```cpp
namespace {
    // only visible in this .cpp file
    void internal_helper() { ... }
    const int INTERNAL_CONSTANT = 42;
}
```

---

## Modern C++

### C++11 — the revolution

C++11 was such a major overhaul that Bjarne Stroustrup himself said "it feels like a new language". most of the "modern C++" features you'll use day-to-day came from C++11.

**`enum class` — strongly typed enums:**

regular C enums have two problems: they're not scoped (names leak into enclosing scope) and they implicitly convert to int. `enum class` fixes both:

```cpp
// old enum — problematic
enum Color { Red, Green, Blue };
enum Direction { North, South, East, West };

int x = Red;     // implicitly converts to int — often accidental
// Red == North  // might compare without error (both are 0)

// enum class — scoped and type-safe
enum class Color { Red, Green, Blue };
enum class Direction { North, South, East, West };

Color c = Color::Red;           // must qualify with class name
// int x = Color::Red;         // COMPILE ERROR — no implicit int conversion
// Color::Red == Direction::North  // COMPILE ERROR — different types
int val = static_cast<int>(c);  // explicit conversion if you need it
```

**initializer_list — aggregate initialization for your own types:**

```cpp
#include <initializer_list>

class NumberList {
    std::vector<int> data;
public:
    NumberList(std::initializer_list<int> init) : data(init) {}
    // now: NumberList nl = {1, 2, 3, 4, 5};
};
```

**thread support:**

```cpp
#include <thread>
#include <mutex>
#include <atomic>

std::mutex mtx;
int shared_counter = 0;

void worker(int id) {
    for (int i = 0; i < 1000; i++) {
        std::lock_guard<std::mutex> lock(mtx);  // RAII lock
        shared_counter++;
    }
}

std::thread t1(worker, 1);
std::thread t2(worker, 2);
t1.join();   // wait for t1 to finish
t2.join();   // wait for t2 to finish
// shared_counter == 2000

// atomic — thread-safe without mutex for simple operations
std::atomic<int> atomic_counter = 0;
// increment from multiple threads safely:
atomic_counter.fetch_add(1);   // atomic increment
atomic_counter++;              // also atomic for atomic types
```

**async and future — easier multi-threading:**

```cpp
#include <future>

// run a function asynchronously, get result later
auto future = std::async(std::launch::async, []() -> int {
    // runs in a separate thread
    std::this_thread::sleep_for(std::chrono::milliseconds(100));
    return 42;
});

// do other work while the async task runs...

int result = future.get();   // blocks until the async task completes
std::cout << result;   // 42
```

### C++14 additions

**generic lambdas** — `auto` in lambda parameters:

```cpp
auto to_string = [](const auto& x) {
    std::ostringstream oss;
    oss << x;
    return oss.str();
};

to_string(42);      // works for int
to_string(3.14);    // works for double
to_string("hello"); // works for string
```

**digit separators** — just for readability:

```cpp
long billion = 1'000'000'000;
double avogadro = 6.022'140'76e23;
int hex_color = 0xFF'AA'BB;
```

**`std::make_unique`** — should always use instead of `new`:

```cpp
// before C++14
std::unique_ptr<int> p(new int(42));  // two allocations, exception safety issue

// C++14
auto p = std::make_unique<int>(42);   // one allocation, exception safe, cleaner
```

### C++17 additions

**structured bindings** — unpack pairs, tuples, and structs:

```cpp
// pairs
auto [key, value] = std::make_pair("hello", 42);

// map iteration
std::map<std::string, int> m = {{"a", 1}, {"b", 2}, {"c", 3}};
for (const auto& [k, v] : m) {
    std::cout << k << ": " << v << "\n";
}

// tuple
auto [x, y, z] = std::make_tuple(1, 2.0, "three");

// custom struct
struct Point { int x, y; };
Point p{3, 4};
auto [px, py] = p;
```

**`if` and `switch` with initializer:**

```cpp
// old way — it leaks into outer scope
auto it = map.find("key");
if (it != map.end()) { ... }
// it is still in scope here even though you're done with it

// new way — it only exists in the if block
if (auto it = map.find("key"); it != map.end()) {
    // use it here
}
// it is gone here — cleaner scope

if (int n = get_value(); n > 0) {
    process(n);
}
```

**`std::optional<T>`** — represent "a value, or nothing":

```cpp
#include <optional>

// instead of returning -1 or nullptr to mean "not found":
std::optional<std::string> find_user(int id) {
    if (id == 1) return "Alice";
    if (id == 2) return "Bob";
    return std::nullopt;   // no user found
}

auto user = find_user(1);
if (user.has_value()) {
    std::cout << *user << "\n";   // "Alice"
}
// or shorter:
if (user) std::cout << *user << "\n";

// with default:
std::string name = find_user(999).value_or("unknown");   // "unknown" if empty

// chaining (C++23):
auto upper = find_user(1).transform([](std::string s) {
    std::transform(s.begin(), s.end(), s.begin(), ::toupper);
    return s;
});
```

**`std::variant<Types...>`** — type-safe union:

```cpp
#include <variant>

std::variant<int, double, std::string> v;

v = 42;
v = 3.14;
v = "hello";

// check what's stored:
if (std::holds_alternative<std::string>(v)) {
    std::cout << std::get<std::string>(v) << "\n";
}

// visit — call different code for each possible type:
std::visit([](const auto& x) {
    std::cout << x << "\n";
}, v);

// with multiple cases:
std::visit([](const auto& x) {
    using T = std::decay_t<decltype(x)>;
    if constexpr (std::is_same_v<T, int>) std::cout << "int: " << x;
    else if constexpr (std::is_same_v<T, double>) std::cout << "double: " << x;
    else std::cout << "string: " << x;
}, v);
```

**`std::string_view`** — non-owning string reference:

```cpp
#include <string_view>

// instead of const std::string& (which requires a std::string to exist):
void process(std::string_view sv) {
    // sv doesn't own the data, just points to it
    std::cout << sv.length() << "\n";
    std::cout << sv.substr(0, 5) << "\n";  // no allocation
}

std::string s = "hello world";
process(s);            // no copy
process("literal");    // works with string literals too — no std::string created
process({s.data(), 5}); // first 5 chars of s — no copy
```

use `std::string_view` instead of `const std::string&` for function parameters that just need to read a string. it's more flexible (works with string literals, substrings, char arrays) with zero overhead.

### C++20 — another big one

**Concepts** — already covered in templates section.

**Ranges:**

```cpp
#include <ranges>

std::vector<int> v = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

// lazy, composable operations with |
auto result = v
    | std::views::filter([](int n) { return n % 2 == 0; })    // keep evens
    | std::views::transform([](int n) { return n * n; })       // square them
    | std::views::take(3);                                      // first 3

for (int n : result) std::cout << n << " ";   // 4 16 36

// these are LAZY — no intermediate containers created
// filter and transform happen element-by-element as you iterate

// creating ranges:
auto nums = std::views::iota(1, 11);   // 1, 2, 3, ..., 10
auto inf = std::views::iota(1);        // 1, 2, 3, ... (infinite)
auto first5 = inf | std::views::take(5);  // 1, 2, 3, 4, 5
```

**`std::format` — type-safe string formatting (like Python's f-strings):**

```cpp
#include <format>

std::string s = std::format("Hello, {}!", "world");
std::string f = std::format("Pi is approximately {:.4f}", 3.14159265);
std::string t = std::format("Hex: {:x}, Oct: {:o}, Bin: {:b}", 42, 42, 42);
// "Hex: 2a, Oct: 52, Bin: 101010"

// with padding and alignment:
std::format("{:>10}", "hello");   // "     hello" (right-aligned)
std::format("{:<10}", "hello");   // "hello     " (left-aligned)
std::format("{:^10}", "hello");   // "  hello   " (center-aligned)
std::format("{:0>5}", 42);        // "00042" (zero-padded)
```

**Coroutines:**

```cpp
#include <coroutine>
#include <generator>  // C++23, or use a library

std::generator<int> fibonacci() {
    int a = 0, b = 1;
    while (true) {
        co_yield a;        // yield a value and suspend execution
        auto next = a + b;
        a = b;
        b = next;
    }
}

for (int n : fibonacci() | std::views::take(10)) {
    std::cout << n << " ";   // 0 1 1 2 3 5 8 13 21 34
}
```

`co_yield` suspends the function and returns a value. next time the caller asks for a value, execution resumes from after `co_yield`. this enables writing lazy sequences and async code in a sequential style.

### C++23 highlights

**`std::print` and `std::println`:**

```cpp
#include <print>

std::println("Hello, {}!", "world");   // println adds newline automatically
std::print("no newline here");
std::println(std::cerr, "error: {}", message);  // print to specific stream
```

**`std::expected<T, E>`** — like optional but carries error info:

```cpp
#include <expected>

std::expected<int, std::string> parse_int(const std::string& s) {
    try {
        return std::stoi(s);   // success — returns the int
    } catch (...) {
        return std::unexpected("not a valid integer: " + s);  // failure
    }
}

auto result = parse_int("42");
if (result) {
    std::cout << *result << "\n";   // 42
} else {
    std::cout << result.error() << "\n";
}

// monadic operations — chain without explicit checks:
auto doubled = parse_int("21")
    .transform([](int n) { return n * 2; });  // applies only on success
```

---

## File I/O

C++ uses stream objects for file I/O. RAII handles closing automatically.

```cpp
#include <fstream>
#include <string>
#include <sstream>

//--- Writing text ---
{
    std::ofstream file("output.txt");  // opens for writing, creates if needed
    if (!file) {
        throw std::runtime_error("failed to open output.txt");
    }

    file << "Hello, World!\n";
    file << "Value: " << 42 << "\n";
    file << "Float: " << std::fixed << std::setprecision(2) << 3.14159 << "\n";
}   // file closed automatically here — RAII

//--- Reading text line by line ---
{
    std::ifstream file("input.txt");
    if (!file) throw std::runtime_error("failed to open input.txt");

    std::string line;
    while (std::getline(file, line)) {
        std::cout << line << "\n";
    }
}

//--- Reading formatted data ---
{
    std::ifstream file("data.csv");
    int id;
    std::string name;
    double score;

    while (file >> id >> name >> score) {
        std::cout << id << " " << name << " " << score << "\n";
    }
}

//--- Reading entire file into string ---
{
    std::ifstream file("readme.txt");
    std::ostringstream ss;
    ss << file.rdbuf();   // dump entire file buffer into stringstream
    std::string contents = ss.str();
}

//--- Append mode ---
{
    std::ofstream log("log.txt", std::ios::app);  // append, don't truncate
    log << "New log entry\n";
}

//--- Binary I/O ---
{
    std::vector<int> data = {1, 2, 3, 4, 5};

    // write binary
    std::ofstream out("data.bin", std::ios::binary);
    out.write(reinterpret_cast<const char*>(data.data()),
              data.size() * sizeof(int));

    // read binary
    std::vector<int> read_back(5);
    std::ifstream in("data.bin", std::ios::binary);
    in.read(reinterpret_cast<char*>(read_back.data()),
            5 * sizeof(int));
}
```

### stringstream — stream operations on strings

```cpp
#include <sstream>

// build a string with stream operations
std::ostringstream oss;
oss << "Player: " << name << " | Score: " << score << " | Time: " << time;
std::string report = oss.str();

// parse a string
std::istringstream iss("42 3.14 hello world");
int n; double d; std::string w1, w2;
iss >> n >> d >> w1 >> w2;   // n=42, d=3.14, w1="hello", w2="world"

// split string by delimiter
std::string csv = "alice,bob,charlie,dave";
std::istringstream stream(csv);
std::string token;
std::vector<std::string> tokens;
while (std::getline(stream, token, ',')) {
    tokens.push_back(token);
}
// tokens = {"alice", "bob", "charlie", "dave"}
```

---

## Common Pitfalls

### Object Slicing

the most dangerous and silent bug in beginner OOP code:

```cpp
class Animal {
public:
    virtual void speak() { std::cout << "...\n"; }
    std::string name;
};

class Dog : public Animal {
public:
    void speak() override { std::cout << name << " says woof\n"; }
    std::string breed;  // Dog-specific data
};

Dog d;
d.name = "Rex";
d.breed = "Husky";

Animal a = d;     // SLICED — Dog's data (breed) is cut off
                  // a only has the Animal part of d
a.speak();        // calls Animal::speak, not Dog::speak
                  // "..." instead of "Rex says woof"

// fix: always use references or pointers for polymorphism
Animal& ref = d;
ref.speak();      // "Rex says woof" — correct, virtual dispatch
Animal* ptr = &d;
ptr->speak();     // "Rex says woof" — correct
```

whenever you need polymorphism, work with pointers or references to the base class. never store derived objects in base class value variables.

### Forgetting Virtual Destructor

```cpp
class Resource {
    int* data;
public:
    Resource() : data(new int[100]) {}
    ~Resource() { delete[] data; }  // NOT virtual
};

class ExtendedResource : public Resource {
    std::string name;  // std::string has its own destructor
public:
    ~ExtendedResource() { }
};

Resource* r = new ExtendedResource();
delete r;   // calls ~Resource only, ~ExtendedResource never called
            // name's destructor never called — memory leak
```

**rule:** any class that has virtual functions, or that you intend to be used as a base class, must have a virtual destructor. `virtual ~Base() = default;` is fine.

### Iterator Invalidation

modifying a container while iterating over it invalidates iterators. using an invalidated iterator is undefined behavior:

```cpp
std::vector<int> v = {1, 2, 3, 4, 5};

// WRONG — erase invalidates iterators in vector
for (auto it = v.begin(); it != v.end(); ++it) {
    if (*it % 2 == 0) {
        v.erase(it);   // it is now invalid, ++it in next loop iteration = UB
    }
}

// CORRECT — erase returns the next valid iterator
for (auto it = v.begin(); it != v.end(); ) {
    if (*it % 2 == 0) it = v.erase(it);  // it updated to next valid position
    else ++it;
}

// OR use the erase-remove idiom:
v.erase(std::remove_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; }),
        v.end());
```

different containers have different invalidation rules:
- **vector:** insert/erase at any position invalidates all iterators at or after that position. reallocation invalidates everything.
- **list:** insert/erase invalidates only the erased elements' iterators.
- **map/set:** insert never invalidates. erase only invalidates erased element's iterator.

### Using `new` directly in modern C++

```cpp
// old
MyClass* obj = new MyClass(args);
// ...
delete obj;   // might forget, might not reach due to exception

// modern
auto obj = std::make_unique<MyClass>(args);
// automatically deleted, exception-safe, no delete needed
```

there's almost no reason to use raw `new`/`delete` in modern C++. `make_unique` and `make_shared` cover the common cases.

### shared_ptr Circular References

```cpp
struct Parent {
    std::shared_ptr<Child> child;
};

struct Child {
    std::shared_ptr<Parent> parent;  // creates a cycle!
};

auto p = std::make_shared<Parent>();
auto c = std::make_shared<Child>();
p->child = c;    // parent owns child
c->parent = p;   // child owns parent — cycle, neither ever deleted

// fix: use weak_ptr for the "back" reference
struct Child {
    std::weak_ptr<Parent> parent;  // observes parent without owning
};
```

### Dangling References in Lambdas

```cpp
std::function<int()> make_counter() {
    int count = 0;
    return [&count]() { return count++; };  // DANGEROUS
    // count is a local variable in make_counter
    // when make_counter returns, count is destroyed
    // the lambda holds a reference to a dead variable
}

auto c = make_counter();
c();   // undefined behavior — accessing dead count

// fix: capture by value
return [count]() mutable { return count++; };
// or allocate count on heap:
return [count = std::make_shared<int>(0)]() { return (*count)++; };
```

### `using namespace std` in Headers

```cpp
// BAD — in a header file:
#include <algorithm>
using namespace std;   // forces everyone who includes this header
                       // to have all std names in their global scope
                       // can cause conflicts they didn't ask for

// GOOD — use std:: explicitly in headers, or
// limit using namespace to function scope in .cpp files:
void my_function() {
    using namespace std;   // scoped to this function only
    cout << "fine here\n";
}
```

---

## Debugging

### GDB with C++

```bash
g++ -g -std=c++20 -o program program.cpp   # -g for debug info
gdb ./program
```

GDB commands:
```
run [args]           — start the program
break main           — breakpoint at main
break MyClass::method — breakpoint at class method
break file.cpp:42   — breakpoint at line
next                 — next line, step over function calls
step                 — next line, step INTO function calls
finish               — run until current function returns
continue             — resume until next breakpoint
print var            — print variable value
print *ptr           — print what pointer points to
print obj.member     — print struct/class member
info locals          — print all local variables
backtrace (bt)       — show call stack
up / down            — move up/down the call stack
ptype var            — print the C++ type of variable
info vtbl obj        — show virtual function table for object
set print object on  — show actual derived type of polymorphic pointers
watch var            — pause when var changes
```

### AddressSanitizer + UBSan

catches: heap overflow, stack overflow, use-after-free, use-after-return, memory leaks, null pointer dereference, signed integer overflow, invalid casts:

```bash
g++ -fsanitize=address,undefined -g -std=c++20 -o program program.cpp
./program
```

when something wrong happens, it prints exactly what, on which line, with a full call stack. use this during development.

### Valgrind

```bash
valgrind --leak-check=full --show-leak-kinds=all ./program
```

slower but catches more subtle memory bugs, especially leaks from complex scenarios.

### clang-tidy — static analysis

catches issues before running:

```bash
clang-tidy program.cpp -checks=* -- -std=c++20
```

finds: using `new` instead of smart pointers, missing `override`, performance issues, modernization opportunities, style problems.

### Undefined Behavior Sanitizer

```bash
g++ -fsanitize=undefined -g -o program program.cpp
```

specifically catches: signed integer overflow, null pointer dereference, out-of-bounds array access, misaligned access, calling virtual functions on null. combine with ASan for maximum coverage.

---

## Questions

think about each one before scrolling. the ones that get you are the ones worth studying.

---

**Q1:** what is the only real difference between `class` and `struct` in C++?

---

**Q2:** what does this print?
```cpp
#include <iostream>

class Animal {
public:
    void speak() { std::cout << "animal\n"; }
};

class Dog : public Animal {
public:
    void speak() { std::cout << "woof\n"; }
};

int main() {
    Animal* a = new Dog();
    a->speak();
    delete a;
}
```

---

**Q3:** now change `speak` to `virtual` in Animal. what changes and why?

---

**Q4:** what is object slicing? write an example where it silently produces wrong behavior.

---

**Q5:** what's wrong here, and what's the fix?
```cpp
class Base {
public:
    virtual void method() {}
    ~Base() {}
};

class Derived : public Base {
    std::vector<int> data;
    ~Derived() { std::cout << "Derived destroyed\n"; }
};

Base* obj = new Derived();
delete obj;
```

---

**Q6:** explain the difference between these three parameter types:
```cpp
void f(std::string s);
void f(std::string& s);
void f(const std::string& s);
```
when would you choose each?

---

**Q7:** what does `std::move` actually do to the object? does it immediately move anything?

---

**Q8:** what's the output and in what order?
```cpp
#include <iostream>
#include <memory>

struct Thing {
    std::string name;
    Thing(std::string n) : name(n) { std::cout << name << " created\n"; }
    ~Thing() { std::cout << name << " destroyed\n"; }
};

int main() {
    auto a = std::make_unique<Thing>("A");
    {
        auto b = std::make_unique<Thing>("B");
        std::cout << "inside block\n";
    }
    std::cout << "after block\n";
    return 0;
}
```

---

**Q9:** why does `unique_ptr` have no copy constructor?

---

**Q10:** what's wrong with this shared_ptr usage?
```cpp
struct Node {
    std::string value;
    std::shared_ptr<Node> next;
    std::shared_ptr<Node> prev;
};

auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b;
b->prev = a;
```

---

**Q11:** what does this print?
```cpp
#include <iostream>
#include <string>

class Counter {
    int n;
public:
    Counter(int n) : n(n) {}
    Counter& operator++() { ++n; return *this; }   // prefix
    Counter operator++(int) { Counter tmp = *this; ++n; return tmp; }  // postfix
    int get() const { return n; }
};

int main() {
    Counter c(5);
    Counter a = c++;
    Counter b = ++c;
    std::cout << a.get() << " " << b.get() << " " << c.get() << "\n";
}
```

---

**Q12:** what is RAII? explain it with a real example that isn't just "smart pointer".

---

**Q13:** when you write `template <typename T>`, what does the compiler actually do with it? is there one copy of the function or multiple?

---

**Q14:** what's the bug?
```cpp
std::vector<int> v = {1, 2, 3, 4, 5};

for (auto it = v.begin(); it != v.end(); ++it) {
    if (*it == 3) {
        v.erase(it);
    }
}
```

---

**Q15:** what's the difference between `map` and `unordered_map`? when would you use each?

---

**Q16:** what happens when you call `map["key"]` for a key that doesn't exist?

---

**Q17:** explain the difference between move semantics and copy semantics. why does it matter?

---

**Q18:** what's wrong with this lambda?
```cpp
std::function<void()> get_printer() {
    std::string message = "hello";
    return [&message]() {
        std::cout << message << "\n";
    };
}

auto printer = get_printer();
printer();
```

---

**Q19:** what is `noexcept` and why does it matter for move constructors specifically?

---

**Q20:** what's the difference between `std::optional<T>` and returning a raw pointer? when does optional make more sense?

---

**Q21:** write a template class `Pair<A, B>` that stores two values of potentially different types. support: constructor, `.first()`, `.second()`, `operator==`, and `operator<<`.

---

---

## Answers

---

**A1:**
the only difference is default member access. in a `class`, everything is `private` by default — you need `public:` to make members accessible. in a `struct`, everything is `public` by default. everything else — virtual functions, inheritance, constructors, destructors, templates, operator overloading — works identically in both. convention: use `struct` for plain data holders with no real encapsulation, use `class` when you have private data and methods forming a proper interface.

---

**A2:**
prints `animal`. `speak` is not `virtual`. the compiler sees `Animal*`, and since `Animal::speak` is not virtual, it resolves the call based on the *pointer type* at compile time — `Animal::speak`. the actual object type (`Dog`) is irrelevant. this is static dispatch.

---

**A3:**
with `virtual void speak()` in `Animal`, it prints `woof`. virtual functions use a vtable. when you call a virtual method through a pointer/reference, the runtime looks up the vtable pointer stored in the actual object (`Dog`), finds `Dog::speak`, and calls that. this is dynamic dispatch — resolved at runtime based on the actual object type, not the pointer type. the key insight: the virtual keyword is how C++ implements the "same message, different behavior" idea of polymorphism.

---

**A4:**
object slicing happens when a derived class object is assigned to a base class *value* variable (not a pointer or reference). the derived class's extra data gets "sliced off":

```cpp
class Base { public: virtual void id() { std::cout << "Base\n"; } };
class Derived : public Base {
    int extra = 99;
public:
    void id() override { std::cout << "Derived, extra=" << extra << "\n"; }
};

Derived d;
Base b = d;      // sliced — extra is gone, vtable is Base's vtable
b.id();          // "Base" — not "Derived, extra=99"
                 // no warning, compiles clean, wrong behavior
```

the fix is always use `Base*` or `Base&` when working polymorphically, never `Base` as a value type.

---

**A5:**
`Base` has a non-virtual destructor. when `delete obj` is called on a `Base*`, only `~Base` runs. `~Derived` is never called. `data` (the `std::vector<int>`) is never destroyed. its memory leaks. fix: `virtual ~Base() = default;` or `virtual ~Base() {}`. with a virtual destructor, `delete obj` looks up the vtable, finds `~Derived`, calls it, which then automatically calls `~Base` afterward. both destructors run in the right order.

---

**A6:**
`void f(std::string s)` — pass by value. creates a full copy of the argument. the function works on its own independent copy. caller's string is unaffected. expensive for large strings. use when the function needs its own copy to modify or store.

`void f(std::string& s)` — pass by reference. no copy. function directly accesses caller's string and can modify it. use when you intend to modify the caller's string.

`void f(const std::string& s)` — pass by const reference. no copy, cannot modify. this is the right default for any non-trivial type you're just reading. cheaper than value (no copy), safer than non-const reference (can't accidentally modify), and works with temporary values too.

---

**A7:**
`std::move` doesn't move anything. it's purely a cast — it casts the argument to `T&&` (rvalue reference), which signals to the compiler "this object can be moved from". the actual moving (stealing internal data, leaving the source in an empty state) happens in the move constructor or move assignment operator that subsequently gets invoked. if a type has no move constructor, `std::move` just causes a copy. after `std::move`, you should treat the source as empty/invalid — only reassign or destroy it.

---

**A8:**
```
A created
B created
inside block
B destroyed
after block
A destroyed
```
`A` is created first. block starts, `B` is created. "inside block" prints. block ends — `B`'s unique_ptr goes out of scope, destructor called, "B destroyed". "after block" prints. `main` returns — `A`'s unique_ptr goes out of scope, "A destroyed". RAII in action: destruction is automatic, predictable, and in reverse order of construction.

---

**A9:**
because `unique_ptr` represents *exclusive ownership* — exactly one `unique_ptr` owns the object at any time. if you could copy it, you'd have two `unique_ptr`s both owning the same object. when both go out of scope, both would try to `delete` the same pointer — double-free, undefined behavior. to transfer ownership, you use `std::move`, which explicitly says "give ownership to the new unique_ptr and leave the old one null". copying is intentionally deleted.

---

**A10:**
circular reference — memory leak. `a->next = b` means a owns b (b's reference count is 1). `b->prev = a` means b owns a (a's reference count is 1). when `a` and `b` local variables go out of scope, the reference count on each drops to 0... except it doesn't — `a` is still referenced by `b->prev`, and `b` is still referenced by `a->next`. both reference counts stay at 1. neither object is ever deleted. the fix: `prev` should be a `weak_ptr<Node>`. weak_ptrs don't participate in reference counting, breaking the cycle.

---

**A11:**
`5 7 7`. `Counter a = c++` — postfix increment. `c++` returns a copy of `c` before incrementing (copy saved in `a`, c becomes 6). `Counter b = ++c` — prefix increment. `c` incremented first to 7, then `b` is a copy of the already-incremented value. both `b` and `c` are 7. final output: `a.get()=5`, `b.get()=7`, `c.get()=7`.

---

**A12:**
RAII = Resource Acquisition Is Initialization. the idea: tie a resource's lifetime to an object's lifetime. acquire the resource in the constructor, release it in the destructor. since C++ guarantees destructors run when objects go out of scope (even if exceptions are thrown), cleanup is automatic and exception-safe.

concrete example — a scoped timer:
```cpp
class ScopedTimer {
    std::string name;
    std::chrono::high_resolution_clock::time_point start;
public:
    ScopedTimer(std::string n)
        : name(n), start(std::chrono::high_resolution_clock::now()) {}

    ~ScopedTimer() {
        auto end = std::chrono::high_resolution_clock::now();
        auto ms = std::chrono::duration_cast<std::chrono::milliseconds>(end - start);
        std::cout << name << " took " << ms.count() << "ms\n";
    }
};

void slow_function() {
    ScopedTimer timer("slow_function");   // starts timing
    // ... do work ...
}   // timer destructor runs here — prints elapsed time automatically
    // even if an exception is thrown
```

other RAII examples: `std::unique_ptr` (memory), `std::lock_guard` (mutex), `std::fstream` (file handles), database connection wrappers.

---

**A13:**
the compiler generates a separate version of the function for each distinct type it's instantiated with. `max_val<int>` and `max_val<double>` are two completely different compiled functions. this is called template instantiation. the template code isn't compiled until it's used — the compiler compiles the template at each instantiation point with the specific type substituted. if you use `Stack<int>` and `Stack<std::string>`, you get two full `Stack` classes in your binary. this is why template code usually lives in headers (the compiler needs to see the implementation to instantiate it).

---

**A14:**
iterator invalidation. `v.erase(it)` erases the element and invalidates `it`. the `++it` on the next loop iteration increments an invalid iterator — undefined behavior. fix: use the return value of `erase`:
```cpp
for (auto it = v.begin(); it != v.end(); ) {
    if (*it == 3) it = v.erase(it);
    else ++it;
}
// or with erase-remove:
v.erase(std::remove(v.begin(), v.end(), 3), v.end());
```

---

**A15:**
`std::map` is a balanced binary search tree (red-black tree). keys are always sorted. O(log n) for lookup, insert, and erase. iterating gives elements in sorted key order. requires keys to support `operator<`.

`std::unordered_map` is a hash table. keys are not sorted. O(1) average for lookup, insert, erase (O(n) worst case with pathological hash collisions). requires keys to be hashable (have `std::hash` specialization).

choose `map` when: you need sorted iteration, keys need to be ordered, key type doesn't have a good hash function. choose `unordered_map` when: you just need fast lookup/insert and don't care about order, and the extra memory and hash function overhead is acceptable.

---

**A16:**
it inserts a default-constructed value and returns a reference to it. for `std::map<std::string, int>`, `m["newkey"]` inserts `{"newkey", 0}` if "newkey" didn't exist, then returns a reference to the 0. the map is modified. this surprises people who expect it to just return 0 without modifying the map. to check if a key exists without inserting, use `m.find("key") != m.end()` or `m.contains("key")` (C++20).

---

**A17:**
copy semantics: to put a copy of a value somewhere, allocate new memory, copy all the data. the original is unchanged. for a vector of a million ints, that means allocating 4MB and copying 4MB of data. expensive.

move semantics: when the source is a temporary (will be destroyed anyway), instead of copying, *steal* the internal data. for the vector case: just copy the internal pointer (8 bytes), size (8 bytes), and capacity (8 bytes) — then set the source's pointer to null. O(1) regardless of vector size. zero data copied.

why it matters: it makes returning large objects from functions cheap, makes STL containers dramatically faster when storing large objects, and enables unique ownership semantics (`unique_ptr` can't be copied but can be moved). before move semantics, a lot of C++ code jumped through hoops to avoid copies.

---

**A18:**
dangling reference. the lambda captures `message` by reference (`[&message]`). `message` is a local variable inside `get_printer`. when `get_printer` returns, `message` is destroyed — its stack memory is reclaimed. the returned lambda holds a reference to dead memory. calling `printer()` accesses that dead memory — undefined behavior, likely garbage output or a crash.

fix: capture by value: `[message]()` — the lambda gets its own copy of the string. or use `std::move` if the lambda takes ownership: `return [message = std::move(message)]() { ... };`.

---

**A19:**
`noexcept` on a function is a promise that it will never throw an exception. if it does throw, `std::terminate` is called immediately.

for move constructors specifically: when `std::vector` needs to grow (reallocate), it moves all existing elements to the new buffer. but if a move constructor could throw, and it throws halfway through, the vector is in an inconsistent state — some elements moved, some not, original buffer partially emptied. that's unrecoverable. so `std::vector` (and other STL containers) only use the move constructor if it's `noexcept`. if it's not, they fall back to the copy constructor (which they can safely roll back on failure). if you don't mark your move constructors `noexcept`, you lose the performance benefit of move semantics inside STL containers.

---

**A20:**
`std::optional<T>` stores the value directly inside itself (no heap allocation). it has a boolean flag indicating whether the value is present. when you return `std::optional`, the value is either there or it isn't — no need to manage a heap allocation, no need to check for null and then also worry about who owns the pointer.

returning a raw pointer to mean "not found" has several problems: who owns the pointer? do you need to delete it? is null the only "not found" signal or can it mean other errors? how do you avoid use-after-delete?

use `optional` when: a function might not find/produce a value, "no result" is a valid and expected outcome (not an error), you want to avoid dynamic allocation for the maybe-present value, and you want the type system to enforce that callers check for absence before using the value.

use a pointer when: the caller already has ownership of the object and just needs a reference to it, or you're working with polymorphic types (optional doesn't support polymorphism).

---

**A21:**
```cpp
#include <iostream>

template <typename A, typename B>
class Pair {
    A first_val;
    B second_val;

public:
    Pair(const A& a, const B& b) : first_val(a), second_val(b) {}

    // move constructor for efficiency
    Pair(A&& a, B&& b) : first_val(std::move(a)), second_val(std::move(b)) {}

    A& first() { return first_val; }
    B& second() { return second_val; }

    const A& first() const { return first_val; }
    const B& second() const { return second_val; }

    bool operator==(const Pair& other) const {
        return first_val == other.first_val && second_val == other.second_val;
    }

    bool operator!=(const Pair& other) const {
        return !(*this == other);
    }
};

template <typename A, typename B>
std::ostream& operator<<(std::ostream& os, const Pair<A, B>& p) {
    return os << "(" << p.first() << ", " << p.second() << ")";
}

// helper function for type deduction (like std::make_pair)
template <typename A, typename B>
Pair<A, B> make_pair_custom(A&& a, B&& b) {
    return Pair<A, B>(std::forward<A>(a), std::forward<B>(b));
}

// usage:
// Pair<std::string, int> p("hello", 42);
// std::cout << p << "\n";           // (hello, 42)
// std::cout << p.first() << "\n";   // hello
// p.second() = 99;                  // modifiable
// auto p2 = make_pair_custom(3.14, true);  // Pair<double, bool>
```

---

*that's C++. it's genuinely a lot — one of the most complex languages you can learn. but you don't need all of it at once.*

*start here: write a class that manages some resource (a dynamic array, a file, a linked list). give it a proper constructor, destructor, copy constructor, and move constructor. understand why each one exists. then add templates so it works for any type. that alone will build more intuition than reading docs for a week.*

*GL bro*
