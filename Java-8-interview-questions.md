https://www.geeksforgeeks.org/lambda-expressions-java-8/
https://www.cognizantsoftvision.com/blog/functional-programming-within-java-part-1/
https://github.com/vidyasekaran/interview/wiki/Java--cloud---microservices---docker
https://www.journaldev.com/2752/java-8-interface-changes-static-method-default-method

Java 8 features

1.Functional programming

2.Lambda expressions.

3.Stream api.

4.Optional class to avoid nullpointers.

5.Default methods in interfaces.

6.Static methods in interfaces.

6.Type inference used in lambda and method reference.

7.Async operation - CompletableFuture future.

----

Functional programming - Functional programming is based on mathematical functions. With functional programming, the new concepts were defined:  pure function and higher-order function.

i) A function is a pure function if for the same input parameters, the return value must always be the same.

ii) A function is a higher-order function if it can take a function as parameter or return a function. For instance Collections.sort(List<T> list, Comparator<? super T> c) is a higher-order function because we can pass a comparator to the sort method using a lambda function. We will see, in the following, what a lambda function is.


Java 8 is the first version of Java that supports this programming paradigm. The new concepts introduced starting with java 8 and which make possible the functional programming in Java are:

1. Functional interfaces - An interface with single abstract method is called functional interface. 
An example is java.lang.Runnable.

2. Lambda expressions - Lambda expressions basically express instances of functional interfaces, lambda expressions implement the only abstract function and therefore implement functional interfaces. Lambda expressions allow passing a function as an input parameter for another function.  A lambda expression consists of two parts separated by the “->” operator. The left side of the operator represents the list of input parameters, while the right side represents the function body.

Lambda expression syntax:
(parameters) -> { statements };

3.Stream api - First of all, please note that "Streams are not collections". java.util.stream is introduced to process elements in sequence. Streams are wrappers for collections and arrays. They wrap an existing collection to support operations expressed with lambdas, so you specify what you want to do, not how to do it. 

Java 8 Stream intermediate operations return another Stream which allows you to call multiple operations in a form of a query. Stream intermediate operations do not get executed until a terminal operation is invoked. All Intermediate operations are lazy, so they’re not executed until a result of a processing is actually needed. Traversal of the Stream does not begin until the terminal operation of the pipeline is executed.

Here is the list of all Stream intermediate operations:
filter() map() flatMap() distinct() sorted() peek() limit() skip()

4. Optional class to avoid nullpointers- Optionals are not functional interfaces, instead it's a nifty utility to prevent NullPointerException.


5. Default methods in interfaces

Java 8 interface default methods will help us in avoiding utility classes, such as all the Collections class method can be provided in the interfaces itself.

6. Static methods in interfaces.

As mentioned above, the static methods in interface are similar to default method so we need not to implement them in the implementation classes. We can safely add them to the existing interfaces without changing the code in the implementation classes. Since these methods are static, we cannot override them in the implementation classes.


4. Difference between map and flatMap methods in Java 8

Answer: Both map and flatMap can be applied to a Stream and they both return a Stream. The difference is that the map operation produces one output value for each input value, whereas the flatMap operation produces an arbitrary number (zero or more) values for each input value. This is reflected in the arguments to each operation.

The map operation takes a Function, which is called for each value in the input stream and produces one result value, which is sent to the output stream.

The flatMap operation takes a function that conceptually wants to consume one value and produce an arbitrary number of values.

source : https://www.java2novice.com/java_interview_questions/java-8-map-flatmap-differences/

https://www.java2novice.com/java_interview_questions/java-8-closure-lambda-diff/

