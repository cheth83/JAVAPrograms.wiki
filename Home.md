**Java**
Statically typed language
 
Java compiler (javac program), compiles the Java source code (.java files), into Java bytecodes (.class files).
Java bytecodes are the intermediate language. It is called intermediate because it is not understandable and executable by the real computing device, the CPU, so it is an intermediate form between the source code and the CPU-executable “native” machine code.

**How program executes in JVM**  
**Interpreting** - Executing the intermediate code directly. In other and better words, “interpreting” the intermediate code. JVM is (or more properly has) a Java language interpreter. As you know, JVM is executed by running the “java” program. These are usually slower.  
**(JIT compiler) Just In Time** - Just before executing the intermediate code, compiling it into the native code, and letting the CPU run the very freshly generated native code. So the compilation is Just In Time of the execution.
Just-in-time compilation is also known as dynamic translation.  
**(AOT compiler) Ahead Of Time** - Before everything, before running the program, compiling the intermediate code to the native code and letting the CPU run it from the beginning. So the compilation is before/Ahead Of execution Time.

**JVM Compilers-**. 
Current JIT compiler is called HotSpot. HotSpot contains two separate JIT compilers, known as C1 and C2.  
A Java program starts off in interpreted mode. After a bit of execution, frequently called methods are identified and compiled - first using C1 and then, if HotSpot detects an even higher number of calls, the method will be recompiled using C2. This strategy is known as "Tiered Compilation" and is the default approach taken by HotSpot.
C2 was enormously successful but delivering diminishing returns in recent years and no major improvements have been implemented in the compiler in the last several years and code has become hard to maintain and extend.  
**Graal** – Java based JIT complier introduced in Java 10 for experimentation.
It brings Ahead of Time (AOT) compilation in java world. It also supports polyglot language interpretation.
Graal is a complete rewrite of the JIT compiler in Java from scratch. Previous JIT complier was written in c++.
 
 
**Mechanism provided by OOP for reusing implementation**  
_Inheritance_ -> is-a relationship. SubClass is a type if SuperClass. Car is-a Vehicle.  
_Composition_ -> has-a relationship. Computer has processor, Memory, etc.  
Composition is the strongest form of association, which means that the object(s) that compose or are contained by one object are destroyed too when that object is destroyed.  
Summary - Composition should be favoured over inheritance.
 
**Java 11 (Sep 2018, Java 11 is the second LTS release after Java 8)**  
New String methods.  
New File methods.  
Optional.isEmpty().  
Local-Variable Syntax for Lambda Parameters.  
Java HelloWorld.java -> can directly run program. This in turn compiles java program and then runs.  
HTTP Client (java.net.http).
 
 
**Java 10 (Mar 2018)**  
**Local variable Type Inference**  
var can be used instead of actual data type. Based on RHS information, compiler assigns correct data type during compilation.  
var is not a keyword, It’s a reserved type name.  
anonymous class types or objects can be assigned to var.  
var can be used for Non Denotable Type (An expression that cannot be inferred to a specific type is known as Non Denotable Type).  
_Example:_  
`var list = new ArrayList<String>(); // infers ArrayList<String>`  
`var stream = list.stream();         // infers Stream<String>`  
_Limitations_  
Cannot use ‘var’ on variables without initialiser. var x;  
Cannot be used for multiple variable definition.  var x = 5, y = 10;  
Null cannot be used as an initialiser for var.          var author = null;  
Cannot have extra array dimension brackets.       var actorArr[] = new Actor[10];  
Poly expressions that have lambdas, method references, and array initialisers, will trigger an error.  
var min = (a, b) -> a < b ? a : b;  
var minimum = Math::min;  
var nums = {1,2,3,4,5};  


**Java 9 (Sep 2017)**  
JShell (Java Shell or REPL – Read, Evaluate, Print Loop).  
Factory Methods for Immutable List, Set, Map and Map.Entry.  
Private methods in Interfaces.  
Java 9 Module System -> Modules, above package.  
Process API Improvements.  
Try with Resources Improvement.  
Reactive Streams.  
HTTP 2 client.  

**Java 8 (March 2014)**  
Interface – Default & Static methods.  
Streams.  
Lambda expressions.  
Date & Time API.  
Options   

**Interface –**
_Default method_
You can provide method implementation by making method default, this doesn’t break implementation classes.
Implementing class can override this method.
_Static method_
Similar to default method but implementing class can’t override this method.

**Stream- **
Collections are in-memory data structure (mostly about storing and accessing data), they hold value.  
whereas Streams is mostly about describing computations on data. The key point here is that the Streams API allows and encourages the elements within a stream to be processed in parallel.  
Iterate through the elements one by one using a for-each loop -> external iteration.  
Iterate through streams API -> internal iteration. 
 
- It doesn’t store data.
- Consumable, there is no way to reference for future usage.
- Supports sequential & Parallel processing

**Stream used lot of Functional interfaces, important one’s are below**.  
_Function<T, R>_ -> takes one type of argument and returns another type.  
_Predicate_ -> predicate against which elements of the stream are tested (Used to filter elements from the stream).  
_Consumer_ -> accepts single argument & doesn’t return. It can be used to perform some action on all the elements of the stream like ex: printing.  
_Supplier_ -> we can generate new values in the stream.  

Intermediate operations (short circuiting operations) -> accepts a stream, does something, returns a new stream.  
Produce finite stream from infinite streams. ex: filter(), map(), sorted(), limit(), flatmap(), etc
 
Terminal operations -> consumes a stream, after this we can’t use stream
forEach(), count(), reduce(), toArray(), collect().
 
 
**Functional Interface**
Interface with exactly one abstract method is called Functional Interface.  
The signature of the abstract method (called function descriptor) can describe the signature of a lambda expression.  
Java compiler could infer the types of the parameters of a lambda expression by using the context in which the lambda appears.  
Method references are syntactic sugar for lambda expressions that forwards their arguments.  

**Lambda Expression** are the way through which we can visualise functional programming.  
As Java is pure OO language, we can’t have functions without objects. That’s why Java language provide support for using lambda expressions only with functional interfaces.  
We can use lambda expressions to instantiate them, this avoids using bulky anonymous class implementation.  
Since there is only one abstract function in the functional interfaces, there is no confusion in applying the lambda expression to the method.  
Lambda Expressions syntax is (argument) -> (body).  
Example: Runnable r1 = () -> System.out.println("My Runnable");  

_Advantages_
1. Reduced lines of code
2. Sequential and Parallel Execution Support
3. Passing behaviours into methods
4. Higher efficiency with laziness
 
**Method and Constructor References**
Is used to refer to a method without invoking it or to a constructor without creating new instance
 
**Functional programming**.  
Functions can be assigned to variables.  
`IntPredicate isDivisible = index -> number % index == 0;`.  
Functions can be passed as parameters to another function.  
Functions can be returned from another function.  

**Java 7 (July 2011)**
* Strings in Switch
* Binary Literals (prefix 0b) ex: int a = 0b100;
* Underscores in Numeric Literals ex: int a = 1,00,000;
* Diamond Syntax
* Try with Resource
* Catching Multiple Exceptions in a single catch block
 
**Java 5**
* Enhanced for-each loop
* VarArgs (int…)
* Annotation
* Generics
* Autoboxing and Unboxing
 
 
Compared to FileReader, **BufferedReader** read relatively large chunks of data from a file at once and keep this data in a buffer. When you ask for the next character or line of data, it is retrieved from the buffer, which reduces the number of times that time-intensive, file-read operations are performed.
To read data from keyboard:
InputStreamReader r=new InputStreamReader(System.in);   
BufferedReader br=new BufferedReader(r);
            br.readline();
 
 **Volatile** keyword
volatile keyword marks a variable to always go to main memory, for both reads and writes, in the case of multiple threads accessing it.
In Java, each thread has a separate memory space known as working memory; this holds the values of different variables used for performing operations. After performing an operation, thread copies the updated value of the variable to the main memory, and from there other threads can read the latest value.
 
**Autoboxing** is the automatic conversion that the Java compiler makes between the primitive types and their corresponding object wrapper classes. For example, converting an int to an Integer, a double to a Double, and so on. If the conversion goes the other way, this is called unboxing.
 
**Wrapper classes** -> int to Integer
As Generics supports only objects, primitives have to be converted everytime, with wrapper classes, this can be handled.

**Thowable** 
1. Exception (used for exceptional conditions that user programs should catch)
* Checked exception (throws at compile time. If some code within a method throws a checked exception, then the method must either handle the exception or it must specify the exception using throws keyword.)
* Un-checked exception (throws at run time - like NullPointer exception)
2. Error (are used by the Java run-time system(JVM) to indicate errors having to do with the run-time environment itself(JRE). StackOverflowError is an example of such an error.)


**Collection (interface)**.  
1. _List_ (interface) extends Collection.  
* ArrayList implements List (dynamic array. Manipulation is slow. better for storing and accessing data).  
* _Vector_ (Synchronized – thread safe, version of ArrayList).  
* _LinkedList_ (doubly linked list. Manipulation is faster. better for manipulation data).  

2. Set (interface) extends Collection
*  HashSet.  
*  LinkedHashSet.  
* SortedSet (interface) extends Set. 
*  TreeSet. 

3.Queue (interface) extends Collection
PriorityQueue implements Queue
                        Deque (interface) extends Queue
                        Blockingqueue (interface) extends Queue
                                                
                                                ArrayDeque
                                                ArrayBlockingQueue
                                                LinkedBlockingQueue
Map (interface)
                SortedMap (interface) extends Map
            NavigableMap (interface) extends SortedMap
                        HashMap
                        Hashtable (Synchronized – thread safe, version of HashMap)
                        LinkedHashMap (maintains insertion order of keys)
                        TreeMap