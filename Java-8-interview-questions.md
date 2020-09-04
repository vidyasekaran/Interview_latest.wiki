In www.geeksforgeeks.org/ you can edit and run the program in site itself

https://www.geeksforgeeks.org/stream-in-java/#:~:text=A%20stream%20is%20a%20sequence,Arrays%20or%20I%2FO%20channels.
https://www.cognizantsoftvision.com/blog/functional-programming-within-java-part-1/
https://github.com/vidyasekaran/interview/wiki/Java--cloud---microservices---docker
https://www.journaldev.com/2752/java-8-interface-changes-static-method-default-method
https://www.journaldev.com/13121/java-9-features-with-examples
https://dzone.com/articles/interface-default-methods-java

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

-- We focus on the functionality as to what need to be done instead of how to do it.

List<String> names = Arrays.asList("Alex", "Charles", "Brian", "David");
//Natural order
Collections.sort(names);    //[Alex, Brian, Charles, David]
//Reverse order
Collections.sort(names, Collections.reverseOrder());    [David, Charles, Brian, Alex]   

Java 8 is the first version of Java that supports this programming paradigm. The new concepts introduced starting with java 8 and which make possible the functional programming in Java are:

1. Functional interfaces - An interface with single abstract method is called functional interface. 
An example is java.lang.Runnable.

2. Lambda expressions - Lambda expressions basically express instances of functional interfaces, lambda expressions implement the only abstract function and therefore implement functional interfaces. Lambda expressions allow passing a function as an input parameter for another function.  A lambda expression consists of two parts separated by the “->” operator. The left side of the operator represents the list of input parameters, while the right side represents the function body.

Lambda expression syntax:
(parameters) -> { statements };

3.Stream api - First of all, please note that "Streams are not collections". Introduced in Java 8, the Stream API is used to process collections of objects. A stream is a sequence of objects that supports various methods which can be pipelined to produce the desired result.

The features of Java stream are –

A stream is not a data structure instead it takes input from the Collections, Arrays or I/O channels.
Streams don’t change the original data structure, they only provide the result as per the pipelined methods.
Each intermediate operation is lazily executed and returns a stream as a result, hence various intermediate operations can be pipelined. Terminal operations mark the end of the stream and return the result.

Java 8 Stream intermediate operations return another Stream which allows you to call multiple operations in a form of a query. Stream intermediate operations do not get executed until a terminal operation is invoked. All Intermediate operations are lazy, so they’re not executed until a result of a processing is actually needed. Traversal of the Stream does not begin until the terminal operation of the pipeline is executed.

Structure of stream   source - intermediate  - terminal 

Here is the list of all Stream intermediate operations:
filter() map() flatMap() distinct() sorted() peek() limit() skip()

Intermediate Operations:


map: The map method is used to returns a stream consisting of the results of applying the given function to the elements of this stream.
List number = Arrays.asList(2,3,4,5);
List square = number.stream().map(x->x*x).collect(Collectors.toList());
filter: The filter method is used to select elements as per the Predicate passed as argument.
List names = Arrays.asList("Reflection","Collection","Stream");
List result = names.stream().filter(s->s.startsWith("S")).collect(Collectors.toList());
sorted: The sorted method is used to sort the stream.
List names = Arrays.asList("Reflection","Collection","Stream");
List result = names.stream().sorted().collect(Collectors.toList());


Terminal Operations:

collect: The collect method is used to return the result of the intermediate operations performed on the stream.
List number = Arrays.asList(2,3,4,5,3);
Set square = number.stream().map(x->x*x).collect(Collectors.toSet());
forEach: The forEach method is used to iterate through every element of the stream.
List number = Arrays.asList(2,3,4,5);
number.stream().map(x->x*x).forEach(y->System.out.println(y));
reduce: The reduce method is used to reduce the elements of a stream to a single value.
The reduce method takes a BinaryOperator as a parameter.

List number = Arrays.asList(2,3,4,5);
int even = number.stream().filter(x->x%2==0).reduce(0,(ans,i)-> ans+i);

Here ans variable is assigned 0 as the initial value and i is added to it .

4. Optional class to avoid nullpointers- Optionals are not functional interfaces, instead it's a nifty utility to prevent NullPointerException.

5. Default methods in interfaces

Java 8 introduces the “Default Method” or (Defender methods) feature, which allows the developer to add new methods to the interfaces without breaking their existing implementation. It provides the flexibility to allow interface to define implementation which will use as the default in a situation where a concrete class fails to provide an implementation for that method.

https://dzone.com/articles/interface-default-methods-java

public interface oldInterface {
    public void existingMethod();
    
    default public void newDefaultMethod() {
        System.out.println("New default method"
              " is added in interface");
    }
}

The following class will compile successfully in Java JDK 8:

public class oldInterfaceImpl implements oldInterface {
    public void existingMethod() {
        // existing implementation is here…
    }
}

//If you create an instance of oldInterfaceImpl:?
oldInterfaceImpl obj = new oldInterfaceImpl ();
// print “New default method add in interface”
obj.newDefaultMethod();


6. Static methods in interfaces.

As mentioned above, the static methods in interface are similar to default method so we need not to implement them in the implementation classes. We can safely add them to the existing interfaces without changing the code in the implementation classes. Since these methods are static, we cannot override them in the implementation classes.


4. Difference between map and flatMap methods in Java 8

Answer: Both map and flatMap can be applied to a Stream and they both return a Stream. The difference is that the map operation produces one output value for each input value, whereas the flatMap operation produces an arbitrary number (zero or more) values for each input value. This is reflected in the arguments to each operation.

The map operation takes a Function, which is called for each value in the input stream and produces one result value, which is sent to the output stream.

The flatMap operation takes a function that conceptually wants to consume one value and produce an arbitrary number of values.

https://www.geeksforgeeks.org/stream-flatmap-java-examples/

map() is used for transformation only, but flatMap() is used for both transformation and flattening.

The list before flattening :

[ [2, 3, 5], [7, 11, 13], [17, 19, 23] ]
The list has 2 levels and consists of 3 small lists. After Flattening, it gets transformed into “one level” structure as shown :

[ 2, 3, 5, 7, 11, 13, 17, 19, 23 ] 


Java 9 Features

Java 9 REPL (JShell)
Factory Methods for Immutable List, Set, Map and Map.Entry - List immutableList = List.of();

jshell> Map nonemptyImmutableMap = Map.of(1, "one", 2, "two", 3, "three")

Java 9 Module System



