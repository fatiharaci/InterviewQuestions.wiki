# What is a Design Pattern
In software engineering, a design pattern is a general repeatable solution to a commonly occurring problem in software design. A design pattern isn't a finished design that can be transformed directly into code. It is a description or template for how to solve a problem that can be used in many different situations.


# What Design Pattern Provides
* Solve Reoccuring Design Problem
* Reuse of the same code (since same problem)
* Actual solutions that are used in industry
* A lot of problems to solve; so a lot of design problems.
* Fixing spaghetti code; provides structure.
* Provides design words; which helps to describe problem better: Pattern Language (depends to application)


# Gang of 4 Design Patterns
* Elements of Reusable OO-SW - Gamma, Helm, Johnson and Vlissides (23 Patterns)

## A. Creational Patterns
* Defines how you handle creating a new object; instead of creating from scratch you just clone the existing.
* For example JS does not have classes instead you clone objects to enhance usage which called prototypes.
* In java and C# classes 

### 1. Singleton Pattern
* One of the simplest patters ever
* Using only object of a class
* Single object is globally accesible
* There is no way to create secondary class

**How to do this?**

If you use a Public Constructor any function can create a secondary object so it is no use.
If you use a Private Constructor then it can only be accesible with in this class so again it is not acceible globally
so
* Declare a **private** class variable : so it can only be called inside the class
* Declare a **public** instance so we can check if already an object; if there is return this if not create new one.

**Examples**
* Preferences of an app
* Software Driver of app
* Printing queue of your printer

### 2. Factory Method Pattern (Factory Object)
* Create a factory object to cut out redundant code. This object is the core of this pattern. Allows you to create other objects
* Concrete Instantiation is the logic behind (new keyword in java)
* You can modify subclasses to edit your code
* Client method does not change. If we require to change anything we just modify the subclasses
* The subclasses inherits the origin object but each subclass has a special create object subclass.
* There is always a concrete product; which can not be updated. There is also a concrete creator which requires a factoryMethod. This method has a unique create object pattern.
* Factory Method Pattern is little bit different than Factory Object. Instead of using the factory object we specify a class.

![](https://github.com/fatiharaci/InterviewQuestions/blob/master/factory%20method.png?raw=true)

* This could be useful when we change the DB of an application. So with little code we can manage the new DB

### 3. Builder Pattern
* Used in cases where you have many parameters.
* It helps to solve immutability problem by using its constructor elsewhere.


## B. Structural Patterns

* Uses relationships and describes how perticular design goal is required.
* Defines what is suitable with what.
* Following critearia can be used to describe structural pattern

### Design Principles
* Decomposotion
* Generalization

### UML Class Diagrams
* Association
* Aggregation
* Composition
* Inheritance
* Interface

**Plus (+)**
The plus sign (+) signifies that the item on that line is available outside the class. Stated in a different way, the plus signs means that we can use these items to affect the state of the class object. The plus signs, therefore, denote Public elements of the class.

**Minus (-)**
If an entry is prefixed with a minus sign (-), it means that the item is available for use only within the class itself. The item is not visible or accessible outside of the class. The minus signs, therefore, mark the Private elements of a class.


_**italic**_
The given info is abstract  

### 3. Facade Pattern 

* Facade is the indicator for what is available; point of entry
* Facade is a wrapper class
* Encapsulates a subsystem in order to hide the subsystem's complexity.
* Removes the need for client classes to manage a subsystem on their own: less coupling between subsystem and client classes.
* Facade can also provide information hiding and seperation of concerns

**Step1**: Design The interface

**Step2**: Implement the interface

**Step3**: Create a facade class and wrap the classes that implement the interface

**Step4**: Use the facade class to hide the subsystem.

### 4. Adapter Design Pattern 

* Helps to connect two different systems in a common interface
* Adapter Class between Client and Adaptee; adapter class is a wrapper class.
* Adapter always wrap the adaptee and expose a target interface to the client
* Clients request is converted to what adaptee is expecting.

**Step1**: Design the target interface

**Step2**: Implement the target interface with adapter class

**Step3**: Send the request from request from the client to the adapter using the target interface


### 5. Composite Design Pattern 

2 Rules:
1. Compose nested structure of objects
2. Deal with the classes of objects uniformly

* A component interface that is a supertype for set of classes(polyformism)- Or Abstact Superclass
* There are two classes: Composite & Leaf Class that implements component class

**The Pattern**

1. Design the interface that defines the overall type
2. Implement the composite class
3. Implement the leaf class There isn't any components in leaf class.

![](https://github.com/fatiharaci/InterviewQuestions/blob/master/composite.png?raw=true)

* A composite object can have another composite object (recursive composition)

![](https://github.com/fatiharaci/InterviewQuestions/blob/master/tree.png?raw=true)


### 6. Proxy Pattern

**Proxy Object** Simplified and Ligthweight version of an object

3 Possible Use Cases

1. Virtual Proxy
2. Protection
3. Remote Access

* Proxy class must have the same interfaces with the RealSubject
* Proxy and RealSubject are subtypes of Subject
* Proxy classs knows about the RealSubject class as an instance.

**Useful for**
* To wrap the subject class
* To have a polymorphic design that the client class can expect the same interface
* Lightweight proxy to use resources better
* Intelligent verification for requests.
* Local representation of a distant system.

### 7. Decorator Pattern

* It is impossible to change a class during run time.
* Decorator aggregates other types of components stack on top of each other
* Concrete Component -> base class that we start from
* It is commonly used design web pages which helps us to reduce number of classes we use.


** How To **

1. Design Component Interface
2. Create base concrete class
3. Implement the interface with abstract decorator class (we can add numereous number of functions)
4. Inherit from the abstact decorator and implement the component with concrete decorator classes


![](https://github.com/fatiharaci/InterviewQuestions/blob/master/webpageexample_decorator.png?raw=true)

** Why Good **

* Add any number of behaviours dynamically in runtime
* Polymorphism is achieved by implementing single interface
* Aggregation lets us stack objects
* 1to1 relationship between objects
* we can run through the line and combine different complexity.
* More flexibility and robustness with low overhead.


## C. Behavioral Patterns

* How objects distrubute work. 
* There is a common goal
* Overall goal and each of the object's effect to it.


### 8. Template Method

* a public template method and abstract methods in the superclass.
* It is useful when two similar classes exists
* Generalization and Inheritance
* Rather than changing 2 similar classes you create a super class in middle. And generilaze code. Then you decide what to do in each.


### 9. Chain of Responsibility 

* Series of handler objects that act together
* Each (Filter)handler try its chance to process it's request
* Exception handler in Java is designed that way
* Each Filter class should handle rules in similar fashion (take-try-pass on) (Template Design Pattern Can be Used to avoid problems)

### 10. State Pattern 

* At run time the if state changes
* we design classes depending of the states of the sw
* Behaviour of the object depending of the state.

### 11. Command Pattern 

* Encapsulates the request as an object of its own.

![](https://github.com/fatiharaci/InterviewQuestions/blob/master/senderreceiver.png?raw=true)

* There is a invoker object that request the correct object.
* Useful for queuing elements.
* Undo/Redo is really suitable
* Each command object has following methods: execeute-unexecute-isrevesible
* Allows us to work with commands as objects
* Can be used to distinguish UI from functionality. So UI will only deal with UI elements not  more

### 12. Mediator Pattern 



# KEY TERMS

### Constructor

_in Java is a block of code similar to a method that’s called when an instance of an object is created_
* A constructor doesn’t have a return type.
* The name of the constructor must be the same as the name of the class.
* Unlike methods, constructors are not considered members of a class.
* A constructor is called automatically when a new instance of an object is created.

### Lazy Creation

_Creation of an object when it is truly required._

### Instantiation

_Creating and object from a class._

### Polymorphism

_The ability to interact with objects of different types in the same way. Usually
achieved through inheritance or through interfaces in Java._


### Abstract Classes
_Abstract classes are classes that contain one or more abstract methods. An abstract method is a method that is declared, but contains no implementation. Abstract classes may not be instantiated, and require subclasses to provide implementations for the abstract methods._

### Abstract​ Superclass​
_A class which must have subclasses in order to be instantiated._

### Wrapper Class​
In general, a wrapper class is any class which "wraps" or "encapsulates" the functionality of another class or component. These are useful by providing a level of abstraction from the implementation of the underlying class or component; for example, wrapper classes that wrap COM components can manage the process of invoking the COM component without bothering the calling code with it. They can also simplify the use of the underlying object by reducing the number interface points involved; frequently, this makes for more secure use of underlying components.



Adapter​ ​pattern​ - a design pattern that connects two incompatible interfaces by fitting between
them and providing a compatible interface to both.
Agile​ ​development​ ​- a family of software development methodologies that encourage
adaptivity, cross-functional collaboration, evolutionary development, early delivery, and
continuous improvement.
Anti-Pattern​ - a commonly-encountered attempted solution to a problem which is
counterproductive or ineffective.
behavioural​ ​patterns​ - design patterns that focus on how objects distribute work.
boundary​ ​object​ - an object which interfaces with objects outside the current system or with
users.
Chain​ ​of​ ​Responsibility​ ​pattern​ ​-​ ​a behavioural pattern for allowing multiple entities to handle
requests.
code​ ​reuse​ ​- using existing code to build new software.
code​ ​smell​ ​- a symptom of bad code.
Command​ ​pattern​ ​-​ ​a behavioural pattern for encapsulating requests as objects.
comments​ ​- annotations to code that clarify its purpose. Can be considered a code smell if
comments are overused to compensate for a lack of clarity in the code.
Composing​ ​objects​ ​principle​ ​- an alternative method of code reuse that uses aggregation
rather than inheritance.
composite​ ​class​ - a class which is designed to contain other classes, including objects of the
same type.
Composite​ ​pattern​ ​-​ ​a design pattern for composing nested structures of objects and dealing
with these objects uniformly.
concrete​ ​instantiation​ - the act of instantiating a class (usually with the new operator in Java).
control​ ​object​ ​- generally, an object whose role is to coordinate the actions of other objects.
Controller​ ​-​ ​coordinates the functions of the model and view components. A control object.
creational​ ​patterns​ - design patterns that involve instantiating concrete objects.
data​ ​class​ ​- a code smell/anti-pattern; a very small class with little more than data.
data​ ​clump​ ​-​ ​a code smell/anti-pattern; a group of frequently-associated data that would be
better encapsulated as an object.
Decorator​ ​pattern​ ​-​ ​a design pattern allowing for added behaviour through wrapping.
design​ ​pattern​ ​-​ a general solution to a commonly occurring problem in software design. Not
characterized by specific code, but rather, best practices for common issues.
Dependency​ ​Inversion​ principle​ ​-​ ​a design principle striving for high-level dependencies
based on abstract superclasses.
divergent​ ​change​ - a code smell/anti-pattern; developers find themselves changing a class in
different, often contradictory ways. Indicates poor separation of concerns.
duplicated​ ​code​ - a code smell/anti-pattern; the same code, sometimes with small changes, is
found in multiple places in the software. Indicates that the developer could make better use of
generalization.
entity​ ​object​ - an object that encapsulates what the software is interested in representing.
Usually provides methods for interacting with the data therein.
Facade​ ​pattern​ - a design pattern that involves encapsulating a complex system in a simple
interface.
Factory​ ​Method​ ​pattern​ - a pattern that delegates concrete instantiation to a method of a
subclass.
Factory​ ​Object​ - any object whose main purpose is concrete instantiation, i.e. actually creating
objects
feature​ ​envy​ ​-​ ​a code smell/anti-pattern; two classes that would be better together, usually
indicated by frequently invoking each other's methods.
Gang​ ​of​ ​Four​ ​-​ ​the four co-authors of the textbook: ‘Design Patterns: Elements of Reusable
Object-Oriented Software’, a seminal work in object-oriented design and the source of many
design patterns.
generalization​ ​- a design principle dictating that behaviour should be generalized where
possible. General solutions can be applied more widely.
inappropriate​ ​intimacy​ - a code smell/anti-pattern; two classes that should have a further
degree of separation.
information​ ​hiding​ - a design principle dictating that information that is not essential outside a
class should be hidden from other classes. Sometimes synonymous with encapsulation.
inheritance​ ​- when a subtype or subclass inherits behaviours and methods from the supertype
or superclass.
Interface​ ​Segregation​ ​principle​ ​- a design principle that recommends having smaller, more
specific interfaces so that clients are not dependent on methods that they do not use.
large​ ​class​ ​-​ ​a code smell/anti-pattern; a class is very large. Indicates that there may need to
be better separation of concerns. What is considered "large" may vary considerably depending
on complexity.
lazy​ ​creation/lazy​ ​initialization​ - instantiating an object when it is needed rather than at
startup, improving boot time.
leaf​ ​class​ - a class that cannot or should not be subtyped. Can be enforced with the final
keyword in Java.
long​ ​method​ ​- a code smell/anti-pattern; a method is very large. Indicates that there may need
to be better separation of concerns. What is considered large may vary considerably, e.g.
initializing visual elements is typically code-heavy.
long​ ​parameter​ ​list​ - a code smell/anti-pattern; a method has a long list of parameters, making
the method difficult to use properly. Can sometimes be fixed by passing parameter objects that
encapsulate common parameters.
Mediator​ ​pattern​ ​-​ ​a behavioural pattern in which a central object coordinates the activities of
many objects.
message​ ​chains​ ​- a code smell/anti-pattern; a chain of object returns and methods calls is
strung together. A violation of the principle of least knowledge.
MVC​ ​pattern​ ​-​ ​stands for Model, View, Controller. A pattern that separates data, display, and
control functions into separate roles.
Model​ ​-​ ​the data or 'backend' component of the MVC pattern. An entity object.
Observer​ ​pattern​ ​-​ ​a behavioural pattern for event handling.
Open/Closed​ ​principle​ ​-​ ​a design principle dictating that an object should be open to
extension, but closed to modification.
pattern​ ​language​ ​-​ ​a method of describing good design practices or patterns in a field of
expertise.

primitive​ ​obsession​ - a code smell/anti-pattern; inappropriate or extensive use of primitive data
types.
principle​ ​of​ ​least​ ​knowledge​ ​- a design principle stating that classes should know about and
interact with as few other classes as possible. Also called the Law of Demeter. Similar to the
"need to know" principle in organizations.
Refactoring​ - the process of changing code so that external behaviours and interfaces are
unchanged but internal structure is improved.
refused​ ​bequest​ ​-​ ​a code smell; subclasses are inheriting methods that they do not need.
Could be an indication that the method should be defined in subclasses.
Separation​ ​of​ ​concerns​ ​-​ ​a design principle dictating that a program should separate different
concerns or functions into separate objects or processes. Allows for easier maintenance and
loose coupling.
shotgun​ ​surgery​ ​-​ ​a change in one place that necessitates many other changes; a symptom of
tight coupling.
Singleton​ ​pattern​ - a design pattern that enforces a single instantiation of a class that is
globally accessible.
speculative​ ​generality​ ​- a code smell/anti-pattern; defining a superclass or interface before it is
needed.
State​ ​pattern​ ​-​ ​a behavioural pattern for handling requests taking into account the current state
of the object.
structural​ ​patterns​ - design patterns that describe how objects are connected to one another.
subclass​ - a class that inherits from a parent class, called a superclass.
subtype​ - a data type that inherits from a parent type, called a supertype.
switch​ ​statements​ ​-​ ​a code smell/anti-pattern; using switch statements to dictate behaviour
where polymorphism is a better solution.
Template​ ​Method​ ​pattern​ ​-​ ​a behavioural pattern that allows for similar behaviour to be
inherited by multiple subclasses.
View​ - the display or user-interface component of the MVC pattern. A boundary object or
objects because they are responsible for interfacing with the user.