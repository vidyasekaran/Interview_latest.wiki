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

8. Garbage collector in Java 8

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

without optional

String[] words = new String[10];   
        String word = words[5].toLowerCase();   
        System.out.print(word); 

result : Exception in thread "main" java.lang.NullPointerException

With Optional

String[] words = new String[10];   
        Optional<String> checkNull =  
                      Optional.ofNullable(words[5]);   
        if (checkNull.isPresent()) {   
            String word = words[5].toLowerCase();   
            System.out.print(word);   
        } else  
            System.out.println("word is null");   
    }   

result : word is null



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


Date conversion in java

https://www.quora.com/What-is-the-difference-between-format-and-parse-in-Java-date

You probably mean dateformat.parse() and dateformat.format().

dateformat.format() formats a java date object to a user readable string representation.

If you have the string representation, you can use dateformat.parse() to get the Date object.

See following code for example

import java.text.SimpleDateFormat;
import java.text.DateFormat; import java.util.Date;
public class StringToDateExample1 {
public static void main(String[] args)throws Exception {
final Date originalDate = new Date(System.currentTimeMillis());
final DateFormat df = new SimpleDateFormat("MM/dd/yyyy hh:mm:ss");

//java date object to a user readable string representation String stringFormattedDate = df.format(originalDate);

//If you have the string representation, you can use dateformat.parse() to get the Date object. Date parsedDateFromStringFormat = df.parse(stringFormattedDate);

System.out.println(stringFormattedDate);

}


Garbage collector in Java 8

https://www.geeksforgeeks.org/types-of-jvm-garbage-collectors-in-java-with-implementation-details/#:~:text=Garbage%20collection%20is%20the%20mechanism,space%20consumed%20by%20unused%20objects.&text=Basically%20garbage%20collector%20use%20Mark,provides%20four%20different%20garbage%20collectors.

a) Serial Garbage Collector: Single threaded freezes all other jvm application threads until gc completes

java -XX:+UseSerialGC -jar GFGApplicationJar.java

b) Parallel Garbage Collector: Parallel Garbage Collector is the default garbage collector in Java 8. 
It is also known as Throughput collector. Parallel Garbage Collector is same as Serial Garbage Collector because Parallel Garbage Collector also freezes the running threads of the application while performing the garbage collection. 

But the difference is, Parallel Garbage Collector uses multiple threads to perform cleaning of unused heap area. The advantage of using Garbage Collector as default GC is we can mention few attributes for the garbage collector, like

How many threads, can garbage collector use to perform garbage collection
java -XX:+UseParallelGC -XX:ParallelGCThreads=NumberOfThreads -jar GFGApplicationJar.java

Maximum pause can garbage collector take while performing garbage collection Implementation:
java -XX:+UseParallelGC -XX:MaxGCPauseMillis=SecInMillisecond -jar GFGApplicationJar.java

c) CMS Garbage collector: CMS Garbage collector is known as concurrent mark-sweep garbage collector. This garbage collector uses multiple threads to scan the heap memory consistently to the mark objects that are unused and then sweep the marked objects. As we know, Serial garbage collector and Parallel garbage collector freeze the running threads of the application while performing the garbage collection. 

But CMS Garbage collector will perform freezing of running threads i.e. application pause in two cases only:
i) While performing the garbage collection, If there is a change in heap memory in parallel.
ii) While marking the referenced objects in the old generation space.

If we compare CMS collector with Parallel garbage collector, CMS collector uses more CPU to ensure better application throughput.
java -XX:+UseParNewGC -jar GFGApplicationJar.java

d) G1 Garbage Collector: Firstly G1 Garbage Collector is introduced in JDK 7. Initially, It was designed to provide better support for larger heap memory application. G1 Garbage Collector is the default garbage collection of Java 9.

Unlike other collectors, the G1 collector partitions the heap space into multiple equal-sized regions. Basically it is mainly designed for an application having heap size greater than 4GB. It divides the heap area into multiple regions vary from 1MB to 32MB. While performing the garbage collection, G1 Garbage Collector mark the heap region which has objects that are in use throughout the heap. By the help of this garbage collector has the information about the regions that contains most use less objects and garbage collector first perform the garbage collection on that region only. Thats why it is known as G first garbage collector. G1 also does compact the free heap space just after garbage collection that makes G1 Garbage Collector better than other garbage collectors. G1 Garbage Collector is the default garbage collector of Java 9.

java -XX:+UseG1GC -jar GFGApplicationJar.java
