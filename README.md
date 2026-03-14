# C++ — The Actually Complete Guide

> *your friends asked for this so here it is. C++ is C but someone strapped a rocket to it and also made it 10x more complicated. buckle up.*

---

## Table of Contents

1. [C++ vs C — what actually changed](#cpp-vs-c)
2. [Setting Up](#setting-up)
3. [Your First C++ Program](#your-first-cpp-program)
4. [New Basics — what C++ adds to C](#new-basics)
5. [References](#references)
6. [Classes and Objects — the big one](#classes-and-objects)
7. [Constructors and Destructors](#constructors-and-destructors)
8. [Inheritance](#inheritance)
9. [Polymorphism and Virtual Functions](#polymorphism-and-virtual-functions)
10. [Operator Overloading](#operator-overloading)
11. [Templates](#templates)
12. [The Standard Template Library (STL)](#the-stl)
13. [Smart Pointers — modern memory management](#smart-pointers)
14. [Move Semantics and Rvalue References](#move-semantics)
15. [Lambda Functions](#lambda-functions)
16. [Exception Handling](#exception-handling)
17. [Namespaces](#namespaces)
18. [Modern C++ — C++11 through C++23](#modern-cpp)
19. [File I/O in C++](#file-io)
20. [Common Pitfalls](#common-pitfalls)
21. [Debugging](#debugging)
22. [Questions](#questions)
23. [Answers](#answers)

---

## C++ vs C

okay so first thing — C++ is not just "C with classes". it started that way back in the early 80s when Bjarne Stroustrup literally called it "C with Classes", but it's grown into something way bigger. C++ is arguably the most powerful and complex programming language that actually gets used at scale.

stuff C++ adds on top of C:
- **classes and objects** — object-oriented programming, the whole deal
- **references** — like pointers but cleaner and safer
- **templates** — write code that works for any type, compiler figures out the rest
- **the STL** — a massive standard library with vectors, maps, sets, algorithms
- **smart pointers** — automatic memory management without a garbage collector
- **exceptions** — actual error handling with try/catch
- **operator overloading** — make your own types work with +, -, ==, etc
- **namespaces** — avoid name collisions in large projects
- **move semantics** — pass large objects around without copying them

C++ is used for: game engines (Unreal Engine is almost entirely C++), operating systems, browsers (Chrome's engine), compilers, databases, high-frequency trading, embedded systems, basically anything where performance actually matters and you need control.

**is C++ harder than C?** yes. no debate. but if you got through the C tutorial, you can handle this. the fundamentals carry over completely — pointers, memory, types, all of it still applies. C++ just gives you more tools, and more tools means more ways to mess up.

---

## Setting Up

same deal as C but with a couple differences.

### Compiler

GCC and Clang both handle C++ natively.

```bash
g++ --version    # C++ compiler (GCC)
clang++ --version  # Clang's C++ compiler
```

if you have `gcc` you almost certainly have `g++` already.

### Editor

**Zed** handles C++ great — syntax highlighting, LSP support, fast as always. zed.dev if you somehow don't have it yet.

VSCode with the C/C++ extension also works fine. CLion is the full IDE option if you want that.

### Compiling C++

```bash
g++ hello.cpp -o hello          # basic compile
g++ -Wall -Wextra -std=c++20 -o hello hello.cpp   # with warnings + C++20
./hello
```

C++ files use `.cpp` extension (sometimes `.cc` or `.cxx` — all fine, `.cpp` is most common).

**always compile with a standard specified.** `-std=c++17` or `-std=c++20` — without it you might be using an old default and miss modern features. this guide uses C++17/20 features throughout.

```bash
# full recommended flags during development:
g++ -Wall -Wextra -std=c++20 -g -fsanitize=address,undefined -o program program.cpp
```

---

## Your First C++ Program

```cpp
#include <iostream>

int main() {
    std::cout << "Hello, world!" << std::endl;
    return 0;
}
```

**`#include <iostream>`**
instead of `stdio.h`, C++ uses `iostream` for input/output. `iostream` gives you `cout` (console output) and `cin` (console input).

**`std::cout << "Hello, world!" << std::endl;`**
`cout` is the output stream. `<<` is the insertion operator — it "inserts" data into the stream. `std::endl` flushes the buffer and adds a newline. you can also just use `"\n"` which is faster since it doesn't flush:

```cpp
std::cout << "Hello\n";          // faster
std::cout << "Hello" << std::endl; // flushes buffer, slightly slower
```

**`std::`** — that prefix is the namespace. everything in the C++ standard library lives in the `std` namespace. you'll type `std::` constantly. to avoid that:

```cpp
using namespace std;   // now you can write cout instead of std::cout
cout << "Hello\n";
```

lots of people do this. lots of people also say you shouldn't (namespace pollution in large projects). for small programs it's fine. for anything real, just type `std::`.

---

## New Basics

before getting into classes, here's what C++ changes or adds to the basic language.

### bool is Built In

no `#include <stdbool.h>` needed. `bool`, `true`, `false` just exist:

```cpp
bool found = false;
bool valid = true;
if (found) { ... }
```

### string — actual string type

C++ has a real string type in `<string>`. no more null-terminated char arrays for everything:

```cpp
#include <string>

std::string name = "Alice";
std::string greeting = "Hello, " + name + "!";   // concatenation with +

std::cout << greeting << "\n";         // Hello, Alice!
std::cout << name.length() << "\n";    // 5
std::cout << name[0] << "\n";          // A

name += " Smith";                       // append
std::string sub = name.substr(0, 5);   // "Alice"

// find returns std::string::npos if not found
size_t pos = name.find("Smith");
if (pos != std::string::npos) {
    std::cout << "found at " << pos << "\n";
}
```

you can still use C-style `char*` strings in C++ but there's almost no reason to when `std::string` exists.

### auto — type inference

let the compiler figure out the type:

```cpp
auto x = 42;           // int
auto y = 3.14;         // double
auto s = std::string("hello");  // std::string
auto p = &x;           // int*

// especially useful with long types:
std::vector<std::string> names = {"Alice", "Bob"};
auto it = names.begin();   // std::vector<std::string>::iterator — yikes to type manually
```

`auto` doesn't make C++ dynamically typed — the type is still fixed at compile time, the compiler just infers it so you don't have to write it. overusing `auto` everywhere makes code harder to read, but for complex iterator types and lambdas it's genuinely useful.

### Range-based for loop

```cpp
std::vector<int> nums = {1, 2, 3, 4, 5};

// old way
for (int i = 0; i < nums.size(); i++) {
    std::cout << nums[i] << "\n";
}

// C++11 range-based for — much cleaner
for (int n : nums) {
    std::cout << n << "\n";
}

// use const reference to avoid copying (important for large objects)
for (const auto& n : nums) {
    std::cout << n << "\n";
}
```

### nullptr

C++ has `nullptr` instead of `NULL`. it's type-safe and doesn't have the weird int/pointer ambiguity `NULL` has:

```cpp
int *p = nullptr;
if (p == nullptr) { ... }
```

### constexpr

constant expressions evaluated at compile time — even more powerful than `const`:

```cpp
constexpr int MAX = 100;
constexpr double PI = 3.14159265358979;

// constexpr functions — evaluated at compile time if inputs are constants
constexpr int square(int x) { return x * x; }
constexpr int result = square(5);   // computed at compile time, no runtime cost
```

### Uniform Initialization (C++11)

curly braces work for initializing basically anything:

```cpp
int x{42};
double d{3.14};
std::string s{"hello"};
std::vector<int> v{1, 2, 3, 4, 5};

// prevents narrowing conversions (a safety benefit):
int y{3.14};   // COMPILE ERROR — 3.14 can't fit in int without narrowing
int z = 3.14;  // silently truncates to 3 — no error
```

---

## References

references are one of the biggest additions C++ makes over C. a reference is an alias for an existing variable — another name for the same thing:

```cpp
int x = 42;
int& ref = x;    // ref is a reference to x — same memory, different name

ref = 100;
std::cout << x;    // 100 — x changed because ref IS x
```

**key differences from pointers:**
- references must be initialized when declared (can't have a null reference)
- references can't be reseated (can't make them refer to something else after init)
- no dereferencing syntax needed — `ref` behaves exactly like `x`
- cleaner syntax overall

### References as Function Parameters

this is the main use. instead of passing pointers to modify variables:

```cpp
// C style — pointer
void double_it_c(int *p) { *p *= 2; }
double_it_c(&x);

// C++ style — reference (cleaner, same effect)
void double_it(int& n) { n *= 2; }
double_it(x);   // no & needed at call site
```

### const References

passing large objects to functions without copying them:

```cpp
// BAD — copies the whole string on every call
void print(std::string s) {
    std::cout << s << "\n";
}

// GOOD — const reference, no copy, can't modify it
void print(const std::string& s) {
    std::cout << s << "\n";
}
```

for any non-trivial type (strings, vectors, your own classes), pass by `const&` when you don't need to modify. it's one of the most important C++ habits.

### Rvalue References (&&)

covered more in the move semantics section, but briefly — `&&` binds to temporary values:

```cpp
int&& r = 42;   // rvalue reference to a temporary
```

---

## Classes and Objects

this is the core of object-oriented C++. a class bundles data (member variables) and behavior (member functions / methods) together.

```cpp
class Dog {
public:
    std::string name;
    int age;
    std::string breed;

    void bark() {
        std::cout << name << " says: woof!\n";
    }

    void info() {
        std::cout << name << ", " << age << " years old, " << breed << "\n";
    }
};

Dog d;
d.name = "Rex";
d.age = 3;
d.breed = "Husky";
d.bark();   // Rex says: woof!
d.info();
```

### public / private / protected

access specifiers control who can see what:

```cpp
class BankAccount {
private:
    double balance;      // only accessible inside this class
    std::string owner;

public:
    // getter — read-only access to private data
    double get_balance() const { return balance; }
    std::string get_owner() const { return owner; }

    // setter — controlled write access
    void deposit(double amount) {
        if (amount > 0) balance += amount;
    }

    bool withdraw(double amount) {
        if (amount > 0 && amount <= balance) {
            balance -= amount;
            return true;
        }
        return false;
    }
};

BankAccount acc;
acc.balance = 1000;        // COMPILE ERROR — balance is private
acc.deposit(500);          // fine — deposit is public
std::cout << acc.get_balance();  // 500
```

**default access:** in a `class`, everything is `private` by default. in a `struct`, everything is `public` by default. that's literally the only difference between `class` and `struct` in C++.

### const Member Functions

a method marked `const` promises it won't modify the object:

```cpp
class Circle {
private:
    double radius;
public:
    Circle(double r) : radius(r) {}

    double area() const {          // const — won't modify anything
        return 3.14159 * radius * radius;
    }

    void set_radius(double r) {    // not const — modifies radius
        radius = r;
    }
};
```

mark every getter and read-only method as `const`. it enables them to be called on const objects and communicates intent clearly.

### this Pointer

inside a class method, `this` is a pointer to the current object:

```cpp
class Counter {
private:
    int count;
public:
    Counter& increment() {
        count++;
        return *this;   // return reference to self — enables chaining
    }

    Counter& add(int n) {
        count += n;
        return *this;
    }
};

Counter c;
c.increment().increment().add(5);   // method chaining
```

### static Members

shared across all instances of the class:

```cpp
class Player {
public:
    std::string name;
    static int total_players;   // one copy shared by all Players

    Player(std::string n) : name(n) {
        total_players++;
    }
};

int Player::total_players = 0;   // must define it outside the class

Player p1("Alice");
Player p2("Bob");
std::cout << Player::total_players;  // 2
```

---

## Constructors and Destructors

### Constructors

called automatically when an object is created:

```cpp
class Vec2 {
public:
    double x, y;

    // default constructor
    Vec2() : x(0.0), y(0.0) {}

    // parameterized constructor
    Vec2(double x, double y) : x(x), y(y) {}

    // copy constructor
    Vec2(const Vec2& other) : x(other.x), y(other.y) {}
};

Vec2 a;             // default constructor — (0, 0)
Vec2 b(3.0, 4.0);  // parameterized — (3, 4)
Vec2 c = b;         // copy constructor — copy of b
Vec2 d{1.0, 2.0};  // uniform initialization — also calls parameterized
```

**member initializer list** — the `: x(0.0), y(0.0)` part. this is the right way to initialize member variables. it initializes them directly instead of assigning after construction, which matters for performance and for `const` members:

```cpp
class Thing {
    const int id;       // const — must be initialized, can't be assigned later
    std::string name;

public:
    Thing(int id, std::string name)
        : id(id), name(std::move(name)) {}   // initializer list — only way to set const member
};
```

### Destructors

called automatically when an object goes out of scope or is deleted:

```cpp
class FileHandle {
private:
    FILE *fp;

public:
    FileHandle(const char *path) {
        fp = fopen(path, "r");
        if (!fp) throw std::runtime_error("failed to open file");
    }

    ~FileHandle() {          // destructor — ~ prefix, no return type, no params
        if (fp) {
            fclose(fp);
            fp = nullptr;
        }
    }
};

{
    FileHandle f("data.txt");   // constructor opens file
    // ... use f ...
}   // destructor automatically called here — file closed, no leak
```

this pattern — acquiring a resource in the constructor, releasing it in the destructor — is called **RAII** (Resource Acquisition Is Initialization). it's one of the most important patterns in C++. memory, files, locks, network connections — wrap them in a class and let the destructor handle cleanup automatically. way cleaner than manually remembering to free/close/release.

### The Rule of Five (and Rule of Zero)

if you define any of these, you usually need to define all five:

```cpp
class Buffer {
private:
    int *data;
    size_t size;

public:
    // 1. Constructor
    Buffer(size_t n) : data(new int[n]), size(n) {}

    // 2. Destructor
    ~Buffer() { delete[] data; }

    // 3. Copy constructor
    Buffer(const Buffer& other) : data(new int[other.size]), size(other.size) {
        std::copy(other.data, other.data + size, data);
    }

    // 4. Copy assignment operator
    Buffer& operator=(const Buffer& other) {
        if (this != &other) {           // self-assignment check
            delete[] data;
            size = other.size;
            data = new int[size];
            std::copy(other.data, other.data + size, data);
        }
        return *this;
    }

    // 5. Move constructor (C++11)
    Buffer(Buffer&& other) noexcept : data(other.data), size(other.size) {
        other.data = nullptr;           // leave other in valid but empty state
        other.size = 0;
    }

    // 6. Move assignment (C++11)
    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data;
            data = other.data;
            size = other.size;
            other.data = nullptr;
            other.size = 0;
        }
        return *this;
    }
};
```

**Rule of Zero:** if you use smart pointers and STL containers to manage resources, you don't need to write any of these — the compiler generates correct versions automatically. aim for Rule of Zero in modern C++.

### explicit Constructors

prevent accidental implicit conversions:

```cpp
class Radius {
public:
    double value;
    explicit Radius(double v) : value(v) {}
};

Radius r = 5.0;    // COMPILE ERROR — explicit prevents this
Radius r(5.0);     // fine — direct initialization
Radius r{5.0};     // also fine
```

---

## Inheritance

a class can inherit from another class, getting all its members:

```cpp
class Animal {
public:
    std::string name;
    int age;

    Animal(std::string name, int age) : name(name), age(age) {}

    void breathe() {
        std::cout << name << " is breathing\n";
    }

    virtual void speak() {   // virtual — can be overridden
        std::cout << name << " makes a sound\n";
    }
};

class Dog : public Animal {    // Dog inherits from Animal
public:
    std::string breed;

    Dog(std::string name, int age, std::string breed)
        : Animal(name, age), breed(breed) {}   // call parent constructor

    void speak() override {    // override — replace parent's speak()
        std::cout << name << " says: woof!\n";
    }

    void fetch() {
        std::cout << name << " fetches the ball!\n";
    }
};

Dog d("Rex", 3, "Husky");
d.breathe();   // inherited from Animal
d.speak();     // Dog's version — "Rex says: woof!"
d.fetch();     // Dog's own method
```

### Access in Inheritance

```cpp
class Base {
public:    int pub;       // accessible everywhere
protected: int prot;      // accessible in Base and derived classes
private:   int priv;      // only accessible in Base
};

class Derived : public Base {
    void method() {
        pub = 1;    // fine
        prot = 2;   // fine — protected is accessible in derived
        priv = 3;   // COMPILE ERROR — private is not accessible
    }
};
```

### Constructor Delegation (C++11)

one constructor calling another:

```cpp
class Rect {
    int w, h;
public:
    Rect(int w, int h) : w(w), h(h) {}
    Rect(int side) : Rect(side, side) {}   // delegate to the other constructor
    Rect() : Rect(1) {}                     // chain of delegation
};
```

### Multiple Inheritance

C++ lets a class inherit from multiple parents. powerful, occasionally messy:

```cpp
class Flyable {
public:
    virtual void fly() { std::cout << "flying\n"; }
};

class Swimmable {
public:
    virtual void swim() { std::cout << "swimming\n"; }
};

class Duck : public Flyable, public Swimmable {
public:
    void fly() override { std::cout << "duck flying\n"; }
    void swim() override { std::cout << "duck swimming\n"; }
};
```

the **diamond problem** is the classic gotcha with multiple inheritance — use `virtual` inheritance to solve it, or just restructure to avoid it.

---

## Polymorphism and Virtual Functions

polymorphism = "many forms". one interface, multiple implementations.

```cpp
class Shape {
public:
    virtual double area() const = 0;       // pure virtual — no implementation
    virtual double perimeter() const = 0;  // must be overridden by subclasses
    virtual void print() const {
        std::cout << "Area: " << area() << "\n";
    }
    virtual ~Shape() {}   // virtual destructor — ALWAYS do this in base classes
};

class Circle : public Shape {
    double radius;
public:
    Circle(double r) : radius(r) {}
    double area() const override { return 3.14159 * radius * radius; }
    double perimeter() const override { return 2 * 3.14159 * radius; }
};

class Rectangle : public Shape {
    double w, h;
public:
    Rectangle(double w, double h) : w(w), h(h) {}
    double area() const override { return w * h; }
    double perimeter() const override { return 2 * (w + h); }
};
```

a class with at least one pure virtual function (`= 0`) is an **abstract class**. you can't instantiate it directly, only subclasses that implement all pure virtuals.

### Using Polymorphism

```cpp
std::vector<Shape*> shapes;
shapes.push_back(new Circle(5.0));
shapes.push_back(new Rectangle(3.0, 4.0));
shapes.push_back(new Circle(2.5));

for (Shape* s : shapes) {
    s->print();   // calls the right version based on actual type
}

// clean up
for (Shape* s : shapes) delete s;
```

this works because of the **vtable** — a lookup table the compiler creates for virtual functions. when you call a virtual method through a pointer/reference, it looks up the actual implementation at runtime. this is called dynamic dispatch.

### virtual Destructor

if you ever delete a derived class through a base class pointer, the base class destructor MUST be virtual:

```cpp
Shape* s = new Circle(5.0);
delete s;   // if Shape's destructor isn't virtual, Circle's destructor never runs — memory leak
```

rule: if a class has any virtual functions, give it a virtual destructor.

### final and override

```cpp
class Base {
    virtual void method() {}
};

class Derived : public Base {
    void method() override {}   // override tells compiler "this should override something"
                                // compiler error if nothing to override — catches typos
};

class Leaf final : public Derived {   // final — can't inherit from this
    void method() override final {}   // final — can't override this method
};
```

always use `override`. it costs nothing and catches bugs.

---

## Operator Overloading

make your own types work with built-in operators:

```cpp
class Vec2 {
public:
    double x, y;
    Vec2(double x = 0, double y = 0) : x(x), y(y) {}

    // addition
    Vec2 operator+(const Vec2& other) const {
        return Vec2(x + other.x, y + other.y);
    }

    // subtraction
    Vec2 operator-(const Vec2& other) const {
        return Vec2(x - other.x, y - other.y);
    }

    // scalar multiplication
    Vec2 operator*(double scalar) const {
        return Vec2(x * scalar, y * scalar);
    }

    // equality
    bool operator==(const Vec2& other) const {
        return x == other.x && y == other.y;
    }

    // compound assignment
    Vec2& operator+=(const Vec2& other) {
        x += other.x;
        y += other.y;
        return *this;
    }

    // index operator
    double operator[](int i) const {
        return i == 0 ? x : y;
    }
};

// stream output — defined outside the class
std::ostream& operator<<(std::ostream& os, const Vec2& v) {
    return os << "(" << v.x << ", " << v.y << ")";
}

Vec2 a(1, 2), b(3, 4);
Vec2 c = a + b;              // (4, 6)
std::cout << c << "\n";      // uses our operator<<
Vec2 d = c * 2.0;            // (8, 12)
bool same = (a == b);        // false
```

**what can you overload:** `+`, `-`, `*`, `/`, `%`, `==`, `!=`, `<`, `>`, `<=`, `>=`, `[]`, `()`, `<<`, `>>`, `++`, `--`, `=`, `+=`, `-=` etc.

**what you can't overload:** `::`, `.`, `.*`, `?:`, `sizeof`.

**what not to overload just because you can:** keep operator meaning intuitive. overloading `+` to do subtraction is just evil.

---

## Templates

write code once that works for any type. the compiler generates the type-specific version automatically.

### Function Templates

```cpp
template <typename T>
T max_val(T a, T b) {
    return a > b ? a : b;
}

max_val(3, 5)          // T = int, returns 5
max_val(3.14, 2.71)    // T = double, returns 3.14
max_val('a', 'z')      // T = char, returns 'z'
```

### Class Templates

```cpp
template <typename T>
class Stack {
private:
    std::vector<T> data;

public:
    void push(const T& val) { data.push_back(val); }

    void pop() {
        if (!data.empty()) data.pop_back();
    }

    T& top() { return data.back(); }
    bool empty() const { return data.empty(); }
    size_t size() const { return data.size(); }
};

Stack<int> int_stack;
int_stack.push(1);
int_stack.push(2);
int_stack.push(3);
std::cout << int_stack.top();   // 3

Stack<std::string> str_stack;
str_stack.push("hello");
str_stack.push("world");
```

### Multiple Template Parameters

```cpp
template <typename K, typename V>
class Pair {
public:
    K key;
    V value;
    Pair(K k, V v) : key(k), value(v) {}
};

Pair<std::string, int> p("age", 17);
```

### Template Specialization

override the template for a specific type:

```cpp
template <typename T>
void print(T val) {
    std::cout << val << "\n";
}

// specialization for bool — print "true"/"false" instead of 1/0
template <>
void print<bool>(bool val) {
    std::cout << (val ? "true" : "false") << "\n";
}
```

### Concepts (C++20) — constrain templates

```cpp
#include <concepts>

template <typename T>
concept Numeric = std::is_arithmetic_v<T>;

template <Numeric T>
T add(T a, T b) { return a + b; }

add(1, 2);       // fine — int is numeric
add("a", "b");   // COMPILE ERROR — string doesn't satisfy Numeric
```

much cleaner error messages than the old SFINAE tricks.

---

## The STL

the Standard Template Library. probably the most useful part of C++. a huge collection of containers, algorithms, and utilities.

### vector — dynamic array

```cpp
#include <vector>

std::vector<int> v;
v.push_back(1);      // add to end
v.push_back(2);
v.push_back(3);

v.size()             // 3
v[0]                 // 1 — no bounds check
v.at(0)              // 1 — bounds checked, throws if out of range
v.front()            // 1
v.back()             // 3
v.empty()            // false

v.pop_back();        // remove last element
v.insert(v.begin() + 1, 99);   // insert 99 at index 1
v.erase(v.begin());             // remove first element

// initialize with values
std::vector<int> nums = {5, 2, 8, 1, 9};

// iterate
for (int n : nums) std::cout << n << " ";

// resize
v.resize(10);         // grow to 10 elements (new ones are 0)
v.reserve(100);       // pre-allocate space for 100 (no size change)
```

### string

```cpp
#include <string>

std::string s = "hello world";

s.length()           // 11
s.size()             // same as length()
s.empty()            // false
s[0]                 // 'h'
s.at(0)              // 'h' — bounds checked

s.substr(6, 5)       // "world" — start index, length
s.find("world")      // 6
s.find("xyz")        // std::string::npos if not found

s.replace(0, 5, "goodbye")   // "goodbye world"
s += "!";            // append

// convert to/from numbers
std::string num_str = std::to_string(42);
int n = std::stoi("42");
double d = std::stod("3.14");
```

### array — fixed-size array (safer than C arrays)

```cpp
#include <array>

std::array<int, 5> arr = {1, 2, 3, 4, 5};
arr.size()     // 5 — always works, unlike C arrays
arr[0]         // 1
arr.at(10)     // throws — bounds checked

// works with range-based for, algorithms, etc
for (int n : arr) std::cout << n << " ";
```

### map — key-value store (sorted)

```cpp
#include <map>

std::map<std::string, int> scores;
scores["Alice"] = 95;
scores["Bob"] = 87;
scores["Charlie"] = 92;

scores.size()            // 3
scores["Alice"]          // 95
scores.count("Alice")    // 1 (exists), 0 (doesn't)
scores.find("Bob")       // iterator, or scores.end() if not found

// iterating — comes out sorted by key
for (const auto& [name, score] : scores) {    // structured bindings (C++17)
    std::cout << name << ": " << score << "\n";
}

scores.erase("Bob");
```

### unordered_map — hash map (faster lookup, unsorted)

```cpp
#include <unordered_map>

std::unordered_map<std::string, int> freq;
freq["hello"]++;
freq["world"]++;
freq["hello"]++;

std::cout << freq["hello"];   // 2
// O(1) average lookup vs O(log n) for map
```

### set and unordered_set

```cpp
#include <set>
#include <unordered_set>

std::set<int> s = {3, 1, 4, 1, 5, 9, 2, 6};  // duplicates dropped, sorted
// s = {1, 2, 3, 4, 5, 6, 9}

s.insert(7);
s.count(5)     // 1 (exists)
s.erase(3);

std::unordered_set<std::string> seen;
seen.insert("hello");
if (seen.count("hello")) { ... }   // O(1) lookup
```

### queue and stack

```cpp
#include <queue>
#include <stack>

std::queue<int> q;
q.push(1); q.push(2); q.push(3);
q.front()    // 1 — peek at front
q.pop();     // remove front
q.size()     // 2

std::stack<int> stk;
stk.push(1); stk.push(2); stk.push(3);
stk.top()    // 3 — peek at top
stk.pop();   // remove top
```

### Algorithms

`<algorithm>` has a huge number of functions that work on any range:

```cpp
#include <algorithm>
#include <numeric>

std::vector<int> v = {5, 2, 8, 1, 9, 3};

std::sort(v.begin(), v.end());                    // sort ascending
std::sort(v.begin(), v.end(), std::greater<int>{}); // sort descending

std::reverse(v.begin(), v.end());

auto it = std::find(v.begin(), v.end(), 8);       // find element
bool found = (it != v.end());

int count = std::count(v.begin(), v.end(), 5);    // count occurrences

int total = std::accumulate(v.begin(), v.end(), 0);  // sum

int mx = *std::max_element(v.begin(), v.end());
int mn = *std::min_element(v.begin(), v.end());

// remove duplicates (must be sorted first)
std::sort(v.begin(), v.end());
v.erase(std::unique(v.begin(), v.end()), v.end());

// transform — apply function to each element
std::transform(v.begin(), v.end(), v.begin(),
    [](int x) { return x * 2; });    // lambda — covered later

// remove elements matching condition
v.erase(std::remove_if(v.begin(), v.end(),
    [](int x) { return x % 2 == 0; }),   // remove even numbers
    v.end());
```

### Iterators

iterators are how you navigate containers. they work like pointers:

```cpp
std::vector<int> v = {1, 2, 3, 4, 5};

auto it = v.begin();   // iterator to first element
*it                    // 1 — dereference
++it;                  // advance
*it                    // 2

v.end()   // one PAST the last element — don't dereference this

// manual iteration with iterators
for (auto it = v.begin(); it != v.end(); ++it) {
    std::cout << *it << " ";
}

// reverse iteration
for (auto it = v.rbegin(); it != v.rend(); ++it) {
    std::cout << *it << " ";   // 5 4 3 2 1
}
```

---

## Smart Pointers

raw pointers (`new`/`delete`) are error-prone. smart pointers handle memory automatically. use these instead of raw `new`/`delete` in modern C++.

### unique_ptr — exclusive ownership

```cpp
#include <memory>

// owns the object exclusively — only one unique_ptr per object
std::unique_ptr<int> p = std::make_unique<int>(42);
std::cout << *p << "\n";   // 42

// no manual delete needed — destructor handles it automatically
// can't copy a unique_ptr (exclusive ownership)
// but can move it
std::unique_ptr<int> p2 = std::move(p);   // p is now empty
// p2 owns the object now

// with custom types
auto dog = std::make_unique<Dog>("Rex", 3, "Husky");
dog->bark();   // use -> like a regular pointer
// automatically deleted when dog goes out of scope
```

### shared_ptr — shared ownership

```cpp
// multiple shared_ptrs can own the same object
// uses reference counting — deleted when last shared_ptr goes away
std::shared_ptr<int> p1 = std::make_shared<int>(42);
std::shared_ptr<int> p2 = p1;   // both own the same int

p1.use_count()   // 2 — two owners
p2.reset();      // p2 releases ownership
p1.use_count()   // 1
// int deleted when p1 goes out of scope
```

### weak_ptr — non-owning reference

```cpp
// doesn't affect reference count — used to break circular references
std::shared_ptr<int> sp = std::make_shared<int>(42);
std::weak_ptr<int> wp = sp;   // doesn't increment count

// must lock before using — check if still alive
if (auto locked = wp.lock()) {   // returns shared_ptr, empty if deleted
    std::cout << *locked << "\n";
}
```

### when to use which

- **`unique_ptr`** — default choice. single owner, zero overhead, auto-cleanup
- **`shared_ptr`** — when genuinely multiple owners. has overhead (reference counting)
- **`weak_ptr`** — to break cycles in shared_ptr graphs, or to observe without owning
- **raw pointers** — for non-owning access to something whose lifetime is managed elsewhere. never for ownership in modern C++

```cpp
// good modern C++ — no manual delete anywhere
void process() {
    auto data = std::make_unique<std::vector<int>>();
    data->push_back(1);
    data->push_back(2);
    // automatically cleaned up when function returns
}
```

---

## Move Semantics

one of the most impactful C++11 additions. understanding this separates people who write okay C++ from people who write fast C++.

### The Problem

copying large objects is expensive:

```cpp
std::vector<int> make_data() {
    std::vector<int> v(1000000);
    // fill v with data
    return v;   // before move semantics: copies 1M ints on return
}

std::vector<int> data = make_data();   // expensive copy
```

### Move Semantics Solution

instead of copying, *steal* the internals from a temporary:

```cpp
std::vector<int> v1 = {1, 2, 3, 4, 5};
std::vector<int> v2 = std::move(v1);   // v2 steals v1's internal buffer
// v1 is now empty — its data was moved, not copied
// v2 has the data — zero allocation, zero copy
```

`std::move` casts to an rvalue reference, enabling the move constructor/assignment to kick in.

### Writing a Move Constructor

```cpp
class Buffer {
    int* data;
    size_t size;
public:
    // move constructor
    Buffer(Buffer&& other) noexcept
        : data(other.data), size(other.size) {
        other.data = nullptr;   // leave other in a valid but empty state
        other.size = 0;
    }

    // move assignment
    Buffer& operator=(Buffer&& other) noexcept {
        if (this != &other) {
            delete[] data;
            data = other.data;
            size = other.size;
            other.data = nullptr;
            other.size = 0;
        }
        return *this;
    }
};
```

`noexcept` is important on move constructors — containers like `std::vector` will use the move constructor instead of the copy constructor only if it's `noexcept`.

### RVO and NRVO

Return Value Optimization — the compiler often eliminates copies/moves entirely on return. the `make_data` example above is actually zero-copy on modern compilers without you doing anything:

```cpp
std::vector<int> make_data() {
    std::vector<int> v(1000000);
    return v;   // NRVO — compiler builds v directly in the caller's memory
}
```

just return local objects by value and trust the compiler.

---

## Lambda Functions

anonymous functions you can define inline. huge in modern C++:

```cpp
// basic syntax
auto add = [](int a, int b) { return a + b; };
std::cout << add(3, 4);   // 7

// with explicit return type
auto divide = [](double a, double b) -> double {
    return a / b;
};

// immediately invoked
int result = [](int x) { return x * x; }(5);   // 25
```

### Capture Lists

lambdas can capture variables from the surrounding scope:

```cpp
int multiplier = 3;

auto times_three = [multiplier](int x) {    // capture by value
    return x * multiplier;
};

auto adder = [&multiplier](int x) {          // capture by reference
    multiplier++;
    return x + multiplier;
};

auto capture_all_val = [=](int x) { ... };   // capture all by value
auto capture_all_ref = [&](int x) { ... };   // capture all by reference
```

capture by reference is dangerous if the lambda outlives the captured variable.

### Lambdas with STL Algorithms

this is where lambdas really shine:

```cpp
std::vector<int> nums = {5, 2, 8, 1, 9, 3, 7, 4, 6};

// sort descending
std::sort(nums.begin(), nums.end(), [](int a, int b) { return a > b; });

// count elements > 5
int count = std::count_if(nums.begin(), nums.end(),
    [](int n) { return n > 5; });

// find first even number
auto it = std::find_if(nums.begin(), nums.end(),
    [](int n) { return n % 2 == 0; });

// transform — double each element
std::transform(nums.begin(), nums.end(), nums.begin(),
    [](int n) { return n * 2; });

// remove elements satisfying condition
nums.erase(
    std::remove_if(nums.begin(), nums.end(), [](int n) { return n < 5; }),
    nums.end()
);
```

### Generic Lambdas (C++14)

```cpp
auto print = [](const auto& x) {   // auto parameter — works for any type
    std::cout << x << "\n";
};

print(42);
print("hello");
print(3.14);
```

---

## Exception Handling

C++ has actual exception handling with try/catch/throw:

```cpp
#include <stdexcept>

double divide(double a, double b) {
    if (b == 0) throw std::invalid_argument("division by zero");
    return a / b;
}

int main() {
    try {
        double result = divide(10, 0);
    }
    catch (const std::invalid_argument& e) {
        std::cerr << "Error: " << e.what() << "\n";
    }
    catch (const std::exception& e) {   // catch any standard exception
        std::cerr << "Exception: " << e.what() << "\n";
    }
    catch (...) {                        // catch absolutely anything
        std::cerr << "Unknown exception\n";
    }
}
```

### Standard Exception Types

```cpp
#include <stdexcept>

std::runtime_error("something failed at runtime")
std::logic_error("programmer made a logical error")
std::invalid_argument("bad argument passed")
std::out_of_range("index out of range")
std::overflow_error("arithmetic overflow")
std::bad_alloc   // thrown by new when out of memory
```

### Custom Exceptions

```cpp
class NetworkError : public std::runtime_error {
    int error_code;
public:
    NetworkError(const std::string& msg, int code)
        : std::runtime_error(msg), error_code(code) {}

    int code() const { return error_code; }
};

try {
    throw NetworkError("connection refused", 503);
}
catch (const NetworkError& e) {
    std::cerr << "Network error " << e.code() << ": " << e.what() << "\n";
}
```

### noexcept

mark functions that never throw. allows compiler optimizations:

```cpp
int add(int a, int b) noexcept { return a + b; }   // guaranteed no exception

// if a noexcept function does throw, std::terminate is called
```

### Exceptions vs Error Codes

use exceptions for:
- truly exceptional situations (network failure, file not found, out of memory)
- constructors (they can't return values)
- deep call stacks where propagating error codes would be painful

use error codes/return values for:
- expected failures (user input validation, "file may or may not exist")
- performance-critical code
- C-compatible APIs

---

## Namespaces

avoid name collisions in large projects:

```cpp
namespace math {
    double PI = 3.14159265358979;

    double circle_area(double r) { return PI * r * r; }

    namespace geometry {
        double distance(double x1, double y1, double x2, double y2) {
            double dx = x2 - x1, dy = y2 - y1;
            return std::sqrt(dx*dx + dy*dy);
        }
    }
}

math::circle_area(5.0)
math::geometry::distance(0, 0, 3, 4)   // 5.0
```

### using declarations

```cpp
using math::PI;           // bring one name into scope
using namespace math;     // bring everything — be careful with this

// anonymous namespace — only visible in this file (like static in C)
namespace {
    void internal_helper() { ... }   // can't be accessed from other files
}
```

### inline namespace (C++11) — versioning

```cpp
namespace api {
    inline namespace v2 {   // default version
        void connect() { ... }
    }
    namespace v1 {
        void connect() { ... }
    }
}

api::connect();     // calls v2 (inline namespace is default)
api::v1::connect(); // explicitly call v1
```

---

## Modern C++

### C++11 — the revolution

C++11 was such a massive change that Bjarne Stroustrup said "it feels like a new language". the big ones you haven't seen yet:

**`nullptr`, `auto`, range-based for, lambdas, `unique_ptr`/`shared_ptr`** — all covered above.

**`enum class`** — strongly typed enums:
```cpp
enum class Color { Red, Green, Blue };
enum class Direction { North, South, East, West };

Color c = Color::Red;
// c == 0  // COMPILE ERROR — no implicit conversion to int
// c == Direction::North  // COMPILE ERROR — type-safe

int val = static_cast<int>(c);   // explicit conversion only
```

**initializer_list:**
```cpp
#include <initializer_list>

void print_all(std::initializer_list<int> nums) {
    for (int n : nums) std::cout << n << " ";
}

print_all({1, 2, 3, 4, 5});
```

**`thread`:**
```cpp
#include <thread>
#include <mutex>

std::mutex mtx;
int shared = 0;

void worker(int id) {
    std::lock_guard<std::mutex> lock(mtx);   // RAII lock
    shared++;
    std::cout << "Thread " << id << ": " << shared << "\n";
}

std::thread t1(worker, 1);
std::thread t2(worker, 2);
t1.join();
t2.join();
```

**`async` and `future`:**
```cpp
#include <future>

auto future = std::async(std::launch::async, []() {
    // runs in separate thread
    return expensive_computation();
});

// do other stuff...

int result = future.get();   // wait for result
```

### C++14 additions

**generic lambdas:** `[](auto x) { ... }` — shown above

**`make_unique`:** `std::make_unique<T>(args...)` — should always use this instead of `new`

**binary literals and digit separators:**
```cpp
int flags = 0b10110100;
long big = 1'000'000'000;   // digit separator — just for readability
```

### C++17 additions

**structured bindings:**
```cpp
std::map<std::string, int> m = {{"a", 1}, {"b", 2}};

for (const auto& [key, value] : m) {   // structured binding
    std::cout << key << ": " << value << "\n";
}

auto [x, y] = std::pair{3, 4};
```

**if/switch with init statement:**
```cpp
if (auto it = map.find("key"); it != map.end()) {
    // it only exists in this scope
    std::cout << it->second << "\n";
}
```

**`std::optional`:**
```cpp
#include <optional>

std::optional<int> find_value(std::vector<int>& v, int target) {
    for (int x : v) if (x == target) return x;
    return std::nullopt;   // not found
}

auto result = find_value(nums, 42);
if (result.has_value()) {
    std::cout << *result << "\n";
}
// or
if (result) std::cout << *result << "\n";
```

**`std::variant`:**
```cpp
#include <variant>

std::variant<int, double, std::string> v;
v = 42;
v = 3.14;
v = "hello";

std::cout << std::get<std::string>(v) << "\n";   // "hello"

std::visit([](const auto& x) {
    std::cout << x << "\n";
}, v);
```

**`std::string_view`:**
```cpp
#include <string_view>

// non-owning view into a string — avoids copies
void print(std::string_view sv) {
    std::cout << sv << "\n";
}

std::string s = "hello world";
print(s);            // no copy
print("literal");    // no copy
print(s.substr(0, 5));  // still no copy — just a view
```

### C++20 additions

**concepts:** shown in templates section

**ranges:**
```cpp
#include <ranges>

std::vector<int> nums = {1, 2, 3, 4, 5, 6, 7, 8, 9, 10};

// lazy evaluation — filter and transform without intermediate containers
auto even_squares = nums
    | std::views::filter([](int n) { return n % 2 == 0; })
    | std::views::transform([](int n) { return n * n; });

for (int n : even_squares) std::cout << n << " ";  // 4 16 36 64 100
```

**`std::format` (like python's f-strings):**
```cpp
#include <format>

std::string s = std::format("Hello, {}! You are {} years old.", name, age);
std::string f = std::format("{:.2f}", 3.14159);   // "3.14"
```

**coroutines:**
```cpp
#include <coroutine>

// generator that yields values lazily
std::generator<int> range(int start, int end) {
    for (int i = start; i < end; i++) {
        co_yield i;   // yield value, suspend execution
    }
}

for (int n : range(0, 5)) std::cout << n << " ";  // 0 1 2 3 4
```

**`std::span`:**
```cpp
#include <span>

// non-owning view over contiguous data — like string_view but for any type
void process(std::span<int> data) {
    for (int& x : data) x *= 2;
}

int arr[] = {1, 2, 3, 4, 5};
process(arr);   // works on raw arrays

std::vector<int> v = {1, 2, 3};
process(v);     // works on vectors too
```

### C++23 highlights

**`std::print` and `std::println`** — finally, type-safe printing:
```cpp
#include <print>

std::println("Hello, {}!", name);     // prints with newline
std::print("value: {}", x);          // no newline
```

**`std::expected`** — like optional but carries error info:
```cpp
#include <expected>

std::expected<int, std::string> parse(const std::string& s) {
    if (s.empty()) return std::unexpected("empty string");
    try { return std::stoi(s); }
    catch (...) { return std::unexpected("not a number"); }
}

auto result = parse("42");
if (result) std::cout << *result << "\n";
else std::cout << result.error() << "\n";
```

---

## File I/O

C++ uses streams for file I/O. cleaner than C's `fopen`/`fclose`:

```cpp
#include <fstream>

// writing
std::ofstream out("output.txt");
if (!out) { std::cerr << "failed to open\n"; return 1; }

out << "Hello, " << name << "\n";
out << "Score: " << score << "\n";
// file closed automatically when out goes out of scope (RAII)

// reading
std::ifstream in("data.txt");
if (!in) { std::cerr << "failed to open\n"; return 1; }

std::string line;
while (std::getline(in, line)) {   // read line by line
    std::cout << line << "\n";
}

// reading values
int id; std::string name; float score;
while (in >> id >> name >> score) {
    std::cout << id << " " << name << " " << score << "\n";
}
```

### stringstream — use stream ops on strings

```cpp
#include <sstream>

// build strings
std::ostringstream oss;
oss << "Player: " << name << ", Score: " << score;
std::string result = oss.str();

// parse strings
std::istringstream iss("42 3.14 hello");
int n; double d; std::string s;
iss >> n >> d >> s;   // n=42, d=3.14, s="hello"
```

### Reading Entire File

```cpp
#include <fstream>
#include <sstream>

std::string read_file(const std::string& path) {
    std::ifstream f(path);
    if (!f) throw std::runtime_error("cannot open: " + path);
    std::ostringstream ss;
    ss << f.rdbuf();   // dump entire file buffer into stringstream
    return ss.str();
}
```

---

## Common Pitfalls

stuff that will genuinely trip you up coming from C:

**slicing — copying a derived class into a base class variable:**
```cpp
Dog d("Rex", 3, "Husky");
Animal a = d;    // sliced — Dog-specific data is LOST
a.speak();       // calls Animal::speak, not Dog::speak

Animal& ref = d;  // reference — no slicing
ref.speak();      // calls Dog::speak (if virtual)
```
always use pointers or references for polymorphism.

**forgetting virtual destructor:**
```cpp
class Base { ... };   // no virtual destructor
class Derived : public Base { int* data; ~Derived() { delete data; } };

Base* p = new Derived();
delete p;   // calls Base::~Base, NOT Derived::~Derived — memory leak
```
if your class has any virtual functions, give it a `virtual ~Base() = default;`.

**using `new` directly in modern C++:**
```cpp
// old
MyClass* obj = new MyClass(args);
// ... eventually...
delete obj;   // must remember this

// modern — just don't
auto obj = std::make_unique<MyClass>(args);
// auto-deleted
```

**iterator invalidation:**
```cpp
std::vector<int> v = {1, 2, 3, 4, 5};
auto it = v.begin();
v.push_back(6);   // may reallocate — it is now invalid
*it = 10;         // undefined behavior
```
after modifying a container, don't use iterators from before the modification.

**object slicing in function parameters:**
```cpp
void process(Animal a) { a.speak(); }   // copies, slices
void process(Animal& a) { a.speak(); }  // reference — no slice, virtual dispatch works
void process(const Animal& a) { a.speak(); }  // const ref — best for read-only
```

**signed/unsigned comparison (same as C):**
```cpp
std::vector<int> v = {1, 2, 3};
for (int i = 0; i < v.size(); i++) { }   // warning — int vs size_t
for (size_t i = 0; i < v.size(); i++) { }  // correct
for (int i = 0; i < (int)v.size(); i++) { }  // also fine
// or just use range-based for:
for (const auto& x : v) { }
```

**not using `override`:**
```cpp
class Base { virtual void method() {} };
class Derived : public Base {
    void methd() {}   // typo — not overriding, creating new method, no warning
    void method() override {}  // override catches the typo at compile time
};
```

**capturing `this` in lambdas that outlive the object:**
```cpp
class Timer {
    std::function<void()> callback;
public:
    void set_callback() {
        callback = [this]() { do_something(); };  // dangerous if Timer is destroyed
    }
};
```

**shared_ptr circular references:**
```cpp
struct Node {
    std::shared_ptr<Node> next;   // strong reference
};

auto a = std::make_shared<Node>();
auto b = std::make_shared<Node>();
a->next = b;
b->next = a;   // cycle — neither a nor b ever gets deleted
// fix: use weak_ptr for the back-reference
```

---

## Debugging

### GDB with C++

same as C but with extra commands for C++ features:

```bash
g++ -g -std=c++20 -o program program.cpp
gdb ./program
```

extra GDB commands for C++:
```
info vtbl obj        — show vtable of an object
set print object on  — show actual type of polymorphic objects
ptype variable       — print the C++ type
```

### AddressSanitizer

same flags work for C++:
```bash
g++ -fsanitize=address,undefined -g -std=c++20 -o program program.cpp
./program
```

catches all the same memory bugs plus some C++ specific ones.

### Clang-Tidy — static analysis

```bash
clang-tidy program.cpp -- -std=c++20
```

catches bad patterns like: using `new` directly, missing `override`, performance issues, style problems.

### Compiler Warnings as Errors

during development:
```bash
g++ -Wall -Wextra -Werror -std=c++20 -o program program.cpp
# -Werror turns all warnings into errors
```

you can't miss a warning if it won't compile.

### Valgrind

still works for C++:
```bash
valgrind --leak-check=full ./program
```

though smart pointers make leak checking less necessary.

---

## Questions

actually think about these before scrolling to answers. the tricky ones are the most educational.

---

**Q1:** what's the difference between a `struct` and a `class` in C++?

---

**Q2:** what does this print and why?
```cpp
#include <iostream>

class Animal {
public:
    void speak() { std::cout << "animal sound\n"; }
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

**Q3:** same code but now `speak` is virtual. what changes?
```cpp
class Animal {
public:
    virtual void speak() { std::cout << "animal sound\n"; }
};
```

---

**Q4:** what's wrong here?
```cpp
class Base {
public:
    virtual void method() {}
    ~Base() {}
};

class Derived : public Base {
    int* data = new int[100];
    ~Derived() { delete[] data; }
};

Base* obj = new Derived();
delete obj;
```

---

**Q5:** what's the difference between these three function signatures?
```cpp
void process(std::string s);
void process(std::string& s);
void process(const std::string& s);
```

---

**Q6:** what does `std::move` actually do? does it move anything?

---

**Q7:** what's the output?
```cpp
#include <iostream>
#include <memory>

class Thing {
public:
    Thing() { std::cout << "constructed\n"; }
    ~Thing() { std::cout << "destroyed\n"; }
};

int main() {
    {
        auto p = std::make_unique<Thing>();
        std::cout << "inside block\n";
    }
    std::cout << "after block\n";
    return 0;
}
```

---

**Q8:** what happens when you copy a `unique_ptr`?
```cpp
auto p1 = std::make_unique<int>(42);
auto p2 = p1;   // what happens?
```

---

**Q9:** what is object slicing? show an example where it causes a bug.

---

**Q10:** what's the difference between `override` and `virtual`?

---

**Q11:** find the bug:
```cpp
std::vector<int> v = {1, 2, 3, 4, 5};

for (auto it = v.begin(); it != v.end(); ++it) {
    if (*it % 2 == 0) {
        v.erase(it);
    }
}
```

---

**Q12:** what are the Rule of Three and Rule of Five? when do they apply?

---

**Q13:** what does this print?
```cpp
#include <iostream>

int x = 10;

void foo(int& a, int& b) {
    a = 20;
    b = 30;
}

int main() {
    foo(x, x);
    std::cout << x << "\n";
}
```

---

**Q14:** when should you use `shared_ptr` vs `unique_ptr`?

---

**Q15:** what's a lambda capture and what's the difference between `[=]` and `[&]`?

---

**Q16:** what's wrong with this code?
```cpp
class Timer {
    int interval;
public:
    Timer(int i) : interval(i) {}

    std::function<void()> get_callback() {
        return [this]() {
            std::cout << "interval: " << interval << "\n";
        };
    }
};

std::function<void()> cb;
{
    Timer t(100);
    cb = t.get_callback();
}   // t destroyed here
cb();   // ???
```

---

**Q17:** what is RAII? give a real example.

---

**Q18:** what does `std::optional` solve and when should you use it?

---

**Q19:** what's the difference between compile-time polymorphism and runtime polymorphism in C++?

---

**Q20:** write a generic `Stack<T>` class using `std::vector` internally. it should support `push`, `pop`, `top`, `empty`, and `size`.

---

---

## Answers

---

**A1:**
the only actual difference is default access. in a `class`, members are `private` by default. in a `struct`, they're `public` by default. everything else — inheritance, virtual functions, constructors, templates — works identically in both. the convention is: use `struct` for plain data bundles with no real behavior, use `class` when you have private data and methods encapsulating behavior.

---

**A2:**
prints `animal sound`. even though the actual object is a `Dog`, `speak` is not `virtual` in `Animal`. the compiler resolves the call based on the *pointer type* (`Animal*`), not the actual object type. this is static dispatch — decided at compile time.

---

**A3:**
now it prints `woof`. with `virtual`, the call is resolved based on the *actual object type* at runtime, not the pointer type. this is dynamic dispatch, enabled by the vtable. the vtable stores pointers to the actual implementations, so `Animal*` pointing to a `Dog` object calls `Dog::speak`.

---

**A4:**
`Base` has a non-virtual destructor. when `delete obj` is called on a `Base*` pointing to a `Derived` object, only `Base::~Base` runs. `Derived::~Derived` never runs. `data` is never freed — memory leak. fix: `virtual ~Base() {}` or `virtual ~Base() = default;`. rule: if a class has any virtual functions, make the destructor virtual.

---

**A5:**
`void process(std::string s)` — pass by value. the string is *copied* into the parameter. caller's string is unaffected. expensive for large strings.

`void process(std::string& s)` — pass by reference. no copy. the function CAN modify the caller's string. use when you need to modify it.

`void process(const std::string& s)` — pass by const reference. no copy. function CANNOT modify the string. this is the right choice for read-only access to any non-trivial type.

---

**A6:**
`std::move` doesn't actually move anything. it's just a cast — it casts its argument to an rvalue reference (`T&&`), which tells the compiler "this object can be moved from". the actual moving happens in the move constructor or move assignment operator that gets invoked afterward. if a type doesn't have a move constructor, `std::move` just results in a copy. so `std::move` = "i'm done with this object, steal its guts if you can".

---

**A7:**
```
constructed
inside block
destroyed
after block
```
`make_unique` calls the constructor. when the block ends, the `unique_ptr` goes out of scope, its destructor runs, which calls `delete` on the `Thing`, which triggers `Thing`'s destructor. this is RAII in action — resource cleanup tied to scope, automatic, no manual delete.

---

**A8:**
compile error. `unique_ptr` is not copyable by design — it has exclusive ownership semantics. copying would mean two `unique_ptr`s owning the same object, which defeats the purpose (double-free on destruction). to transfer ownership, use `std::move`: `auto p2 = std::move(p1);` — now p2 owns the int and p1 is empty (null).

---

**A9:**
object slicing is when a derived class object is copied into a base class variable — the derived class's specific data and behavior gets "sliced off":

```cpp
class Animal { public: virtual void speak() { std::cout << "...\n"; } };
class Dog : public Animal {
    std::string breed;
public:
    void speak() override { std::cout << "woof\n"; }
};

Dog d;
Animal a = d;    // SLICED — breed is gone, speak() is Animal's version
a.speak();       // "..." not "woof"
```

fix: use pointers or references for polymorphism, never copy into a base class value type.

---

**A10:**
`virtual` goes on the *base class* declaration and means "this function can be overridden in derived classes". `override` goes on the *derived class* and means "this is intentionally overriding a virtual function from the base class". `override` is checked at compile time — if no matching virtual function exists in the base, it's a compile error. this catches typos and signature mismatches. always use `override` in derived classes.

---

**A11:**
iterator invalidation. `v.erase(it)` invalidates `it`. the `++it` in the loop then increments an invalid iterator — undefined behavior. fix: `erase` returns a valid iterator to the next element:

```cpp
for (auto it = v.begin(); it != v.end(); ) {
    if (*it % 2 == 0) it = v.erase(it);  // erase returns next valid iterator
    else ++it;
}
// or cleaner with erase-remove idiom:
v.erase(std::remove_if(v.begin(), v.end(), [](int x) { return x % 2 == 0; }), v.end());
```

---

**A12:**
Rule of Three (pre-C++11): if you define a destructor, copy constructor, or copy assignment operator, you probably need all three. reason: if you need a custom destructor (you're managing a resource), the default copy operations will do shallow copies — dangerous.

Rule of Five (C++11+): extends to include move constructor and move assignment. if you define any of the five, define all five for correct behavior.

Rule of Zero (modern): use RAII wrappers (smart pointers, STL containers) so you don't need to write any of them. the compiler-generated versions are correct when members manage their own resources properly.

---

**A13:**
prints `30`. `foo` receives two references, both bound to the same `x` (aliasing). `a = 20` sets x to 20. then `b = 30` sets x (same variable) to 30. this is a form of aliasing — two references to the same object. the final value is whatever was written last.

---

**A14:**
use `unique_ptr` by default — single owner, zero overhead, simpler semantics. use `shared_ptr` when you genuinely have multiple owners — a resource that needs to stay alive as long as any of several objects need it. shared_ptr has overhead (atomic reference counting). don't use shared_ptr "just in case" — if there's one clear owner, unique_ptr is correct. use `weak_ptr` alongside `shared_ptr` to break ownership cycles or to observe a resource without extending its lifetime.

---

**A15:**
a lambda capture determines which variables from the surrounding scope the lambda can use. `[=]` captures all local variables by value — the lambda gets copies, the originals can change or go out of scope safely. `[&]` captures all by reference — the lambda uses the original variables directly, but if they go out of scope before the lambda is called, you get dangling references. prefer explicit captures `[x, &y]` over blanket captures so it's clear what the lambda depends on.

---

**A16:**
dangling `this`. the lambda captures `this` (a pointer to `t`). `t` is destroyed at the end of the block. `cb` still holds a lambda that has `this` pointing to destroyed memory. calling `cb()` is undefined behavior — accessing `interval` through a dead pointer. fix: either ensure the `Timer` outlives the callback, or capture by value: `[interval = this->interval]()`.

---

**A17:**
RAII = Resource Acquisition Is Initialization. acquire a resource in the constructor, release it in the destructor. since destructors run automatically when objects go out of scope (or are deleted), cleanup is guaranteed — no "remember to close/free/unlock" needed.

real example — a scoped lock:
```cpp
class ScopedLock {
    std::mutex& mtx;
public:
    ScopedLock(std::mutex& m) : mtx(m) { mtx.lock(); }
    ~ScopedLock() { mtx.unlock(); }
};

void thread_safe_func() {
    ScopedLock lock(my_mutex);   // locked here
    // ... do stuff ...
}   // automatically unlocked here, even if an exception is thrown
```
`std::lock_guard` and `std::unique_lock` from `<mutex>` do exactly this.

---

**A18:**
`std::optional<T>` represents a value that may or may not exist — it's either a `T` or nothing (`std::nullopt`). it solves the "how do I return a value OR indicate failure/absence" problem without using sentinel values (-1, nullptr, empty string) or exceptions.

use it when: a function might not find what it's looking for (search, lookup), a value is genuinely optional, returning nullptr would require heap allocation just to signal failure.

don't use it for error handling where you need to explain *why* it failed — use `std::expected` (C++23) or exceptions for that.

---

**A19:**
compile-time (static) polymorphism: behavior decided at compile time. templates are the main mechanism — `std::sort` takes any container with iterators, function templates work for any compatible type. zero runtime overhead. error messages can be horrible (though concepts in C++20 fix this).

runtime (dynamic) polymorphism: behavior decided at runtime. virtual functions and inheritance. requires a pointer or reference to a base class. has a small overhead (vtable lookup on each virtual call). enables things like storing a `vector<Shape*>` where each element can be a different shape type.

---

**A20:**
```cpp
#include <vector>
#include <stdexcept>

template <typename T>
class Stack {
private:
    std::vector<T> data;

public:
    void push(const T& val) {
        data.push_back(val);
    }

    void push(T&& val) {   // move version for efficiency
        data.push_back(std::move(val));
    }

    void pop() {
        if (empty()) throw std::out_of_range("pop on empty stack");
        data.pop_back();
    }

    T& top() {
        if (empty()) throw std::out_of_range("top on empty stack");
        return data.back();
    }

    const T& top() const {
        if (empty()) throw std::out_of_range("top on empty stack");
        return data.back();
    }

    bool empty() const { return data.empty(); }
    size_t size() const { return data.size(); }
};

// usage
Stack<int> s;
s.push(1); s.push(2); s.push(3);
std::cout << s.top() << "\n";   // 3
s.pop();
std::cout << s.size() << "\n";  // 2
```

---

*that's C++. it's a lot — not gonna lie — but you don't need all of it at once. learn classes, get comfortable, then add templates, then smart pointers, then the rest.*

*first project: rewrite your C linked list in C++ using a class with a proper constructor, destructor, and methods. then add a template so it works for any type, not just int. that alone will teach you more than rereading this.*

*GL bro, C++ is genuinely one of the most powerful things you can learn. takes time but it's worth it.*
