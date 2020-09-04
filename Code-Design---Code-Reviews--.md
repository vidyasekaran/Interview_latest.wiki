https://medium.com/@mari_azevedo/s-o-l-i-d-principles-what-are-they-and-why-projects-should-use-them-50b85e4aa8b6

S.O.L.I.D is an acronym that represents five principles of object-oriented programming and code design theorized by our beloved Uncle Bob (Robert C. Martin) by the year 2000. The author Michael Feathers was responsible for creating the acronym:

[S]ingle Responsibility Principle - A class should have one, and only one, reason to change.
[O]pen/Closed Principle - You should be able to extend a classes behavior, without modifying it.(Use Interface based design)
[L]iskov Substitution Principle - Derived classes must be substitutable for their base classes.
[I]nterface Segregation Principle - Make fine grained interfaces that are client specific. Generic interfaces are difficult to maintain
[D]ependency Inversion Principle - Depend on abstractions, not on concretions.


Code Review Checks
-------------------

1. Check whether SOLID principles are used.
2. Reduce code change by externalizing the values through config files. Ex: In batch Cron expression can be externalized.
3. naming conventions, code formatting, code is easier to understand, access previlege, comments.
4. Promote resuse of code by moving it in utility.
5. Code should be concise if possible use streams to reduce length of code.