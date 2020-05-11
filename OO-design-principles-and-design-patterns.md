
**OO Basic concepts**  
1. Encapsulation
2. Inheritance
3. Polymorphism
4. Abstraction
  
Core idea of OO Design is to achieve - **High Cohesion** and **Low Coupling** components/systems.  
  
# **Design Principle**  
1. Encapsulate what varies (Identify the aspects of your application that vary and separate them from what stays the same).
2. Favor composition over Inheritance.
3. Program to interfaces, not implementations.
4. Strive for loosely coupled designs between objects that interact.
5. Classes should be open for extension but closed for modification.
6. Depend on Abstractions. Do not depend on concrete classes.
7. Only talk to your friends.
8. Don't call us, we'll call you.
9. A class should have only one reason to change.

**OO design principles that are famous**  
* DRY (Don't Repeat Yourself)
* SOLID  
 Single Responsibility Principle  
 Open/Closed Principle  
 Liskov Substitution Principle  
 Interface Segregation Principle  
 Dependency Inversion Principle  
* YAGNI
* GRASP  
* KISS  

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

**The compound Pattern**  
combines two or more patterns into a solution that solves a recurring or general problem.  

