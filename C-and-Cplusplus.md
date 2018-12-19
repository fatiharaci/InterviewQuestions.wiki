
## A. C++ versions

It now supports lambda expressions, automatic type deduction of objects, uniform initialization syntax, delegating constructors, deleted and defaulted function declarations, nullptr, and most importantly, rvalue references — a feature that augurs a paradigm shift in how one conceives and handles objects.



| Version| ISO / COMMENT   |
|---|---|
| C++98 | ISO/IEC 14882:1998  is the first edition.  |  
| C++03 | ISO/IEC 14882:2003  is the second edition and often considered a bugfix, but it has many changes.  |  
| C++11 C++0x| ISO/IEC 14882:2011|  
| C++14 C++1y | ISO/IEC 14882:2014 | 
| C++17, C++1z |  ISO/IEC 14882: 2017 | 

## B. Key Topics

### 1.  Multiple Inheritance in C++
Multiple Inheritance is a feature of C++ where a class can inherit from more than one classes.
The constructors of inherited classes are called in the same order in which they are inherited. For example, in the following program, B’s constructor is called before A’s constructor.

https://www.geeksforgeeks.org/multiple-inheritance-in-c/

`#include<iostream> `
`using namespace std; `
  
`class A `
`{ `
`public: `
  `A()  { cout << "A's constructor called" << endl; } `
`}; `
  
`class B `
`{ `
`public: `
  `B()  { cout << "B's constructor called" << endl; } `
`}; `
  
`class C: public B, public A  // Note the order `
`{ `
`public: `
  `C()  { cout << "C's constructor called" << endl; } `
`}; `
  
`int main() `
`{ `
    `C c; `
    `return 0; `
`} `

_B's constructor called_
_A's constructor called_
_C's constructor called_



* In multiple inheritance class order is the key
* Multiple Inheritance could cause a problem called **The Diamond Problem** which causes to call constructor and destructor more than 1
* Solution to that problem is to use **virtual** keyword this prevents to call constructor more than one time
* However virtual results to have default constructor of an object in order to call parameterized constructor you need to call it inside the class that uses multiple inhertance (Normally without virtual keyword this approach is not correct!)




### 2. C++ for Dynamic Memory
Dynamic memory allocation in C/C++ refers to performing memory allocation manually by programmer. Dynamically allocated memory is allocated on **Heap **and non-static and local variables get memory allocated on **Stack**

### How is it different from memory allocated to normal variables?

For normal variables like “int a”, “char str[10]”, etc, memory is automatically allocated and deallocated. For dynamically allocated memory like “int *p = new int[10]”, it is programmers responsibility to deallocate memory when no longer needed. If programmer doesn’t deallocate memory, it causes memory leak (memory is not deallocated until program terminates).

### How is memory allocated/deallocated in C++?
C uses **malloc**() and **calloc**() function to allocate memory dynamically at run time and uses free() function to free dynamically allocated memory. C++ supports these functions and also has two operators **new **and **delete **that perform the task of allocating and freeing the memory in a better and easier way.



## C. Interview Questions

### 1. What’s the difference between a pointer and a reference?

Pointer could be NULL while reference must be alias for some object; pointer can be reassigned to point to other objects, while reference must always be the alias for the same object.


### 2. What’s the difference between a class and a struct?
C has structs, it has no concept of encapsulation, so everything is public. Inheritance in struct is public by default and in class its private by default.

Being public by default is generally considered a bad idea when taking an object-oriented approach, so in making a form of C that is natively conducive to OOP (you can do OO in C, but it won't help you) which was the idea in C++ (originally "C With Classes"), it makes sense to make members private by default.

On the other hand, if Stroustrup had changed the semantics of struct so that its members were private by default, it would have broken compatibility (it is no longer as often true as the standards diverged, but all valid C programs were also valid C++ programs, which had a big effect on giving C++ a foothold).

In general, people will tend to use struct when they are doing something like how structs are used in C; public members, no constructor (as long as it isn't in a union, you can have constructors in structs, just like with classes, but people tend not to), no virtual methods, etc. Since languages are as much to communicate with people reading the code as to instruct machines (or else we'd stick with assembly and raw VM opcodes) it's a good idea to stick with that.


### 3. What is hard copy and shallow copy?





### 4. 
### 5. 
### 6. 
### 7. 
### 8. 
### 9. 
### 10. 