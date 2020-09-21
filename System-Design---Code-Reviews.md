System Design is the process of defining system architecture, modules, interfaces and the data for a system to satisfy the specified requirements.

A) Object Oriented Principles

B) Object Oriented Analysis and Design

C) Class Relationships (Association, Aggregation,Composition)

D) UML diagrams (Sequence, Class etc)

E) SOLID Design Principles

F) GOF Design Patterns

G) JEE Design Patterns

H) Code review checks

---------------------------------------------------------------------------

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

-------------------------------------------------------------
B) Object Oriented Analysis and Design


----------------------------

C) Class Relationships (Association, Aggregation,Composition)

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



https://medium.com/@mari_azevedo/s-o-l-i-d-principles-what-are-they-and-why-projects-should-use-them-50b85e4aa8b6

S.O.L.I.D is an acronym that represents five principles of object-oriented programming and code design theorized by our beloved Uncle Bob (Robert C. Martin) by the year 2000. The author Michael Feathers was responsible for creating the acronym:

[S]ingle Responsibility Principle - A class should have one, and only one, reason to change.

[O]pen/Closed Principle - You should be able to extend a classes behavior, without modifying it.(Use Interface based design)

[L]iskov Substitution Principle - Derived classes must be substitutable for their base classes.

[I]nterface Segregation Principle - Make fine grained interfaces that are client specific. Generic interfaces are difficult to maintain

[D]ependency Inversion Principle - Depend on abstractions, not on concretions.

---------------------------------------------------------------
D) UML diagrams (Sequence, Class etc)



---------------------------------------------------------------
E) SOLID Design Principles


---------------------------------------------------------------
F) GOF Design Patterns




---------------------------------------------------------------
G) JEE Design Patterns


---------------------------------------------------------------
H) Code review checks


1. Check whether SOLID principles are used.
2. Reduce code change by externalizing the values through config files. Ex: In batch Cron expression can be externalized.
3. naming conventions, code formatting, code is easier to understand, access previlege, comments.
4. Promote resuse of code by moving it in utility.
5. Code should be concise if possible use streams to reduce length of code.