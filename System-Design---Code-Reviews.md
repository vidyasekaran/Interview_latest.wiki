System Design is the process of defining system architecture, modules, interfaces and the data for a system to satisfy the specified requirements.

A) Object Oriented Principles

B) Class Relationships (Association, Aggregation, Composition)

C) SOLID Design Principles

D) GOF Design Patterns

E) JEE Design Patterns

F) Microservices Pattern

G ) Code review checks

-----------------------------------------------------------------------------------------------------------------------------------------------

A) Object Oriented Principles

4 pillars of object oriented principles are
https://medium.com/@cancerian0684/what-are-four-basic-principles-of-object-oriented-programming-645af8b43727

a) Encapsulation
b) Abstraction
c) Polymorphism
d)  inheritance

a) Encapsulation - Hiding of data by restricting access to public methods. Instance variables are kept private and accessor methods are kept public.

b) Abstraction - is concept or idea which is not associated with any particular instance. Using abstract class or interface we express 
the intent instead of actual implementation. In one way one class need not know the internals of another class to class in order to use it. 
In one way we need not know the internals of car to drive it.

c)  Polymorphism - One name many forms static : method overloading, dynamic : method overriding. 

d) Inheritance - expresses  "is a" (inheritance) or "has a" relationship between 2 objects. Using Inheritance, In derived classes we can reuse the code of existing super classes.

B) Object Oriented Analysis and Design

C) Class Relationships (Association, Aggregation,Composition)

D) UML diagrams (Sequence, Class etc)

E) SOLID Design Principles



-------------------------------------------------------------------------------------------------------------------------------------------------

B) Class Relationships (Association, Aggregation,Composition)

https://javarevisited.blogspot.com/2014/02/ifference-between-association-vs-composition-vs-aggregation.html#:~:text=In%20Short%2C%20a%20relationship%20between,one%20object%20uses%20another%20object.

Association - Relationship between 2 objects is called association. Aggregation and Composition are forms of associations between 2 objects. 
An association is known as composition when one object owns another while an association is known as aggregation when one object uses another object.

i) Aggregation - Oragnization and Employee. Employee works for an organization if organization is closed employee can join other Organization.


public class Organization {
    private List employees;
}

public class Employee {
    private String name;   
}


ii) Composition - Human Class owns Hand and Leg Class. When human class is destroyed  Hand and Leg is meaningless.

public class Human{
    //final will make sure engine is initialized
    private final Hand hand;  
       
    public Human(){
       hand = new Hand();
    }
}

class Hand {
    private String type;
}

UML 

Association  A---->B
Composition  A-----<filled>B
Aggregation  A-----<>B

-----------------------------------------------------------------------------------------------------------------------------------------------
C) https://medium.com/@mari_azevedo/s-o-l-i-d-principles-what-are-they-and-why-projects-should-use-them-50b85e4aa8b6

S.O.L.I.D is an acronym that represents five principles of object-oriented programming and code design theorized by our beloved Uncle Bob (Robert C. Martin) by the year 2000. The author Michael Feathers was responsible for creating the acronym:

[S]ingle Responsibility Principle - A class should have one, and only one, reason to change.

[O]pen/Closed Principle - You should be able to extend a classes behavior, without modifying it.(Use Interface based design)

[L]iskov Substitution Principle - Derived classes must be substitutable for their base classes.

[I]nterface Segregation Principle - Make fine grained interfaces that are client specific. Generic interfaces are difficult to maintain

[D]ependency Inversion Principle - Depend on abstractions, not on concretions.


https://deviq.com/single-responsibility-principle/

i) Single Responsibility Principle - The Single Responsibility Principle (SRP) states that a class should have only one reason to change.
The Single Responsibility Principle is closely related to the concepts of coupling and cohesion.  Coupling refers to how difficult to separate linked different aspects of an application are, while cohesion refers to how closely related the contents of a particular class or package may be

If a class has poor cohesion, some part of it may change that only certain depending classes utilize, while the rest of it may remain unchanged.  Nonetheless, classes that depend on the class must all be retested as a result of the change, increasing the total surface area of the application that is affected by the change.  If instead the class were broken up into several, highly cohesive classes, each would be used by fewer other elements of the system, and so a change to any one of them would have a lesser impact on the total system.

Some examples of responsibilities to consider that may need to be separated include:

Persistence
Validation
Notification
Error Handling
Logging
Class Selection / Instantiation
Formatting
Parsing
Mapping


ii) Open-Closed Principle - The Open-Closed Principle (OCP) states that software entities (classes, modules, methods, etc.) OpenClosedPrincipleshould be open for extension, but closed for modification.

https://deviq.com/open-closed-principle/

The simplest way to demonstrate this principle is to consider a method that does one thing. Let’s say it writes to a particular file, the name of which is hard-coded into the method. If the requirements change, and the filename now needs to be different in certain situations, we must open up the method to change the filename. If, on the other hand, the filename had been passed in as a parameter, we would be able to modify the behavior of this method without changing its source, keeping it closed to modification. The Open-Closed Principle can also be achieved in many other ways, including through the use of inheritance or through compositional design patterns like the Strategy pattern.


iii) Liskov Substitution Principle - The Liskov Substitution Principle (LSP) states thatLiskovSubstitution subtypes must be substitutable for their base types. When this principle is violated, it tends to result in a lot of extra conditional logic scattered throughout the application, checking to see the specific type of an object. This duplicate, scattered code becomes a breeding ground for bugs as the application grows.

https://deviq.com/liskov-substitution-principle/

iv) The Interface Segregation Principle (ISP) - The Interface Segregation Principle (ISP) states that clients should not be forced to depend on methods that they do not use.  

public interface IMembership
{
  bool Login(string username, string password);
  void Logout(string username);
  Guid Register(string username, string password, string email);
  void ForgotPassword(string username);
}


Break into specialized interface like below

public interface ILogin
{
  bool Login(string username, string password);
  void Logout(string username);
}
 
public interface IMembership : ILogin
{
  Guid Register(string username, string password, string email);
  void ForgotPassword(string username);
}

v) Dependency Inversion Principle - The Dependency Inversion Principle (DIP) states that high level modules should not depend on low level modules; both should depend on abstractions. Abstractions should not depend on details.  Details should depend upon abstractions

https://deviq.com/dependency-inversion-principle/

Example 1 : Consider a user interface form with a button. When the button is clicked, an event is fired. Within the event, a new instance of a Business Logic Layer (BLL) class is created, and one of its methods is called. Within the BLL class’s method, a new instance of a Data Access Layer (DAL) class is created, and one of its methods is called. This method in turn makes a database query.

The result of this approach is that everything in the system is tightly coupled to the database.  The dependency tree goes UI -> BLL -> DAL -> DB, and these dependencies are transitive. 

Example 2

Consider a user interface form with a button. When the button is clicked, an event is fired. In response to the event, a private member of the form, whose type is simply an interface, has one of its methods called. The ‘new’ keyword is nowhere to be found in the click event handler. The implementation of the interface is provided when the form is created, through a process known as Dependency Injection


-------------------------------------------------------------------------------------------------------------------------------------------------
D) GOF Design Patterns
----------------------
https://howtodoinjava.com/gang-of-four-java-design-patterns/

Design patterns, as name suggest, are solutions for most commonly (and frequently) occurred problems while designing a software.

3 types of design patterns exists and they are 

i) Creational Design Pattern - Creational patterns often used in place of direct instantiation with constructors. They make the creation process more adaptable and dynamic. In particular, they can provide a great deal of flexibility about which objects are created, how those objects are created, and how they are initialized.

Factory -Factory design pattern is most suitable when complex object creation steps are involved. To ensure that these steps are centralized and not exposed to composing classes.

SingleTon - Singleton enables an application to have one and only one instance of a class per JVM.
https://howtodoinjava.com/design-patterns/creational/singleton-design-pattern-in-java/

3. Singleton with static block initialization

ii) Structural Design Pattern - Structural design patterns show us how to glue different pieces of a system together in a flexible and extensible fashion. These patterns help us guarantee that when one of the parts changes, the entire application structure does not need to change.

Decorator - Decorator design pattern is used to add additional features or behaviors to a particular instance of a class, while not modifying the other instances of same class.
https://dzone.com/articles/decorator-design-pattern-in-java

Facade - Facade design pattern provide a unified interface to a set of interfaces in a subsystem. Facade defines a higher-level interface that makes the subsystem easier to use.

iii) Behavioral Design Pattern - Behavioral patterns abstract an action we want to take on the object or class that takes the action.

Strategy	Strategy pattern is used where we choose a specific implementation of algorithm or task in run time – out of multiple other implementations for same task.
https://www.journaldev.com/1754/strategy-design-pattern-in-java-example-tutorial

Template method	Template method pattern defines the sequential steps to execute a multi-step algorithm and optionally can provide a default implementation as well (based on requirements).

Chain of responsibility	Chain of responsibility design pattern gives more than one object an opportunity to handle a request by linking receiving objects together in form of a chain.

Client doesn’t know which part of the chain will be processing the request and it will send the request to the first object in the chain. For example, in our program ATMDispenseChain is unaware of who is processing the request to dispense the entered amount.

Each object in the chain will have it’s own implementation to process the request, either full or partial or to send it to the next object in the chain.

Every object in the chain should have reference to the next object in chain to forward the request to, its achieved by java composition.

----------------------------------------------------------------------------------------------------------------------------------------------
E) JEE Design Patterns (http://www.corej2eepatterns.com/)

These pattern falls into 3 categories 

i) Presentation Tier

   a) Use a Front Controller as the initial point of contact for handling all related requests. The Front Controller centralizes control logic that might otherwise be duplicated, and manages the key request handling activities.

   b) Use Service to Worker to centralize control and request handling to retrieve a presentation model before turning control over to the view. The view generates a dynamic response based on the presentation model. This uses front controller and accesses business delegates.


ii) Business Tier

  a) Service Locator - Use a Service Locator to implement and encapsulate service and component lookup. A Service Locator hides the implementation details of the lookup mechanism and encapsulates related dependencies.

 b) Business Delegate - Use a Business Delegate to encapsulate access to a business service. The Business Delegate hides the implementation details of the business service, such as lookup and access mechanisms.

 c) Session Facade - Use a Session Façade to encapsulate business-tier components and expose a coarse-grained service to remote clients. Clients access a Session Façade instead of accessing business components directly.


iii) Integration Tier

 a) Data Access Object - Use a Data Access Object to abstract and encapsulate all access to the persistent store. The Data Access Object manages the connection with the data source to obtain and store data.


F)Microservices Pattern
https://github.com/vidyasekaran/Interview_latest/wiki/Microservices-pattern

------------------------------------------------------------------------------------------------------------------------------------------------
G) Code review checks

1. Check whether SOLID principles are used.
2. Reduce code change by externalizing the values through config files. Ex: In batch Cron expression can be externalized.
3. naming conventions, code formatting, code is easier to understand, access previlege, comments.
4. Promote resuse of code by moving it in utility.
5. Code should be concise if possible use streams to reduce length of code.