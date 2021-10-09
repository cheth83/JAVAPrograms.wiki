
**OO Basic concepts**  
1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction
  
Core idea of OO Design is to achieve - **High Cohesion** and **Low Coupling** components/systems.  
**Coupling** modules depend on each other in undesirable way. Bulk of s/w design is managing dependency.<br>
  
# **Design Principles**  
1. Encapsulate what varies (Identify the aspects of your application that vary and separate them from what stays the same).
2. Favor composition over Inheritance.
3. Program to interfaces, not implementations.
4. Strive for loosely coupled designs between objects that interact.
5. Classes should be open for extension but closed for modification.
6. Depend on Abstractions. Do not depend on concrete classes.
7. Only talk to your friends, don’t talk to strangers - Demeter’s Law or Law of Least Knowledge.
8. Don't call us, we'll call you. (Hollywood Principle).  
It means that high level modules should call the low level modules. Opposite of this is not true. By following this principle, our code tends to be loosely coupled. Loosely coupled code means that we don’t have unnecessary references to other classes or objects. It helps in maintainability of the software. Hollywood Principle can easily be implemented using events or callbacks. Observer Pattern is a well known example that implements Hollywood Principle.
9. A class should have only one reason to change.

**SOLID**  
Single Responsibility Principle  
* a class should have one and only one reason to change
* only one actor should change it
 
Open/Closed Principle  
Liskov Substitution Principle - Derived types must be completely substitutable for their base types.  
Interface Segregation Principle - Clients should not be forced to implement unnecessary methods which they will not use.  
Dependency Inversion Principle  

# **Design Pattern**  
**The Strategy Pattern**  
Defines a family of algorithms encapsulating each one, and makes them interchangeable. Strategy lets the algorithm vary independently from the clients that use it.  

**The Adapter Pattern**  
Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn’t otherwise because of incompatible interfaces.  

**The Facade Pattern**  
Provides a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use.  

**The Decorator Pattern**  
Attach additional responsibility to an object dynamically. Decorators provide a flexible alternative to subclassing for extending functionality.  

**The Observer Pattern**  
Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.  

**The Iterator Pattern**  
Provide a way to access the elements of an aggregate object sequentially without exposing its underlying representation.  

**The Composite Pattern**  
Compose objects into tree structures to represent whole-part hierarchies. Composite lets clients treat individual objects and compositions of objects uniformly.  

**The Singleton Pattern**  
Ensure a class has only one instance, and provide a global point of access to it.  

**The Factory Method Pattern**  
Define an interface for creating an object but let subclasses decide which class to instantiate. Factory Method lets a class delegate instantiation to the subclasses.  

**The Abstract Factory Pattern**  
Provide an interface for creating families of related or dependent objects without specifying their concrete classes.  

**The State Pattern**  
Allow an object to alter its behavior when its internal state changes. The object will appear to change its class.  

_The compound Pattern_  
_combines two or more patterns into a solution that solves a recurring or general problem._  

# Design patterns Categories  
**Creational design patterns**  
1. Abstract Factory  
Creates an instance of several families of classes  
2. Builder  
Separates object construction from its representation  
3. Factory Method  
Creates an instance of several derived classes  
4. Object Pool  
Avoid expensive acquisition and release of resources by recycling objects that are no longer in use  
5. Prototype  
A fully initialized instance to be copied or cloned  
6. Singleton  
A class of which only a single instance can exist    

**Structural design patterns**
1. Adapter  
Match interfaces of different classes  
2. Bridge  
Separates an object’s interface from its implementation  
3. Composite  
A tree structure of simple and composite objects  
4. Decorator  
Add responsibilities to objects dynamically  
5. Facade  
A single class that represents an entire subsystem  
6. Flyweight  
A fine-grained instance used for efficient sharing  
7. Private Class Data  
Restricts accessor/mutator access  
8. Proxy  
An object representing another object    

**Behavioral design patterns**
1. Chain of responsibility  
A way of passing a request between a chain of objects  
2. Command  
Encapsulate a command request as an object  
3. Interpreter  
A way to include language elements in a program  
4. Iterator  
Sequentially access the elements of a collection  
5. Mediator  
Defines simplified communication between classes  
6. Memento  
Capture and restore an object's internal state  
7. Null Object  
Designed to act as a default value of an object  
8. Observer  
A way of notifying change to a number of classes  
9. State  
Alter an object's behavior when its state changes  
10. Strategy  
Encapsulates an algorithm inside a class  
11. Template method  
Defer the exact steps of an algorithm to a subclass  
12. Visitor  
Defines a new operation to a class without change  

# Software design principles that are famous  
* DRY (Don't Repeat Yourself)
* YAGNI
* GRASP (General Responsibility Assignment Software Principles)  
* KISS (Keep it Simple, Stupid)  
