
## C++ versions

It now supports lambda expressions, automatic type deduction of objects, uniform initialization syntax, delegating constructors, deleted and defaulted function declarations, nullptr, and most importantly, rvalue references — a feature that augurs a paradigm shift in how one conceives and handles objects.



| Version| ISO / COMMENT   |
|---|---|
| C++98 | ISO/IEC 14882:1998  is the first edition.  |  
| C++03 | ISO/IEC 14882:2003  is the second edition and often considered a bugfix, but it has many changes.  |  
| C++11 C++0x| ISO/IEC 14882:2011|  
| C++14 C++1y | ISO/IEC 14882:2014 | 
| C++17, C++1z |  ISO/IEC 14882: 2017 | 

## Key Topics

### Multiple Inheritance in C++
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


## Key Interview Questions

### 1. What’s the difference between a pointer and a reference?

Pointer could be NULL while reference must be alias for some object; pointer can be reassigned to point to other objects, while reference must always be the alias for the same object.

### 1. 
### 1. 
### 1. 
### 1. 
### 1. 
