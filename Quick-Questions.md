### Unit Test Nedir
Bir Class'ı alıp içindeki tüm methodları tek tek test etmek.

### What is the Constructor


###  Immutable (no Mutability)
* Değişemezliği ifade eder.
* Aslında OO da bu durum o objeden yeni bir tane obje yaratıp onu kullanmamız demektir. 
* kabaca immutable olan bir class'ın içeriği değiştiren her method'u yeni bir referans döner.
* bir objenin immutable olmasi demek, o objenin state'inin o obje yaratildiktan sonra asla degismemesi demektir. bu tip objelerin state'leri, disariya bagimli oldugu icin state'in obje yaratildiktan sonra degistirilememesi, thread-safe uygulamalar icin gereklidir.


### Dependency Object / Dependecny Injection

* A needs a B to do its job.
* We can either create fetch or receive B
* If you have a model that fetchs a DB object; This a dependency
* Instead of creating dependencies yourself; you ask third party object or framework to do so. This is called a dependency object.
* DI decouples the construction of the object from its dependencies
* **Dependency Innversion Principle** It means we need another object for each principle;

### Latest Versions of SW

* C# 7.3
* Java Version 8
* Python 3.7.0 - 2.7.15
* C++14 2014


### Dynamic Variable Advantages & Disadvantages
* Dynamic Variable is a varible that is created in the runtime by a program
* Pointer contains a memory adress as its value. Dynamic variables are not pointers
* There are no dynamic variables in Java. Java variables have to be declared in the source code (*).
* Memory in your C++ program is divided into two parts − The stack − All variables declared inside the function will take up memory from the stack. The heap − This is unused memory of the program and can be used to allocate the memory dynamically when program runs.

* Dynamic variables : When instance of the class is created, each object has its own copy of dynamic variables. Values of this variables will be different for each object, 
* Static variable : These are class level variables. The value of these variables will be shared among all the objects of the class. When one of the object changes its value that will be the latest value available for other objects.

**Advantages of Static**
* It is explicitly known what to use with a variable
* Easy to debug

**Disadvantages of Dynamic**
* Cost of the time to allocate memory
*  Dynamic typed languages are hard to debug

### What is serialization in Java
Serialization is a mechanism of converting the state of an object into a byte stream. Deserialization is the reverse process where the byte stream is used to recreate the actual Java object in memory. This mechanism is used to persist the object.

### Sealed class nedir ne zaman kullanirsin? 
Sealed classes are used to restrict the inheritance feature of object oriented programming. Once a class is defined as a sealed class, the class cannot be inherited.
