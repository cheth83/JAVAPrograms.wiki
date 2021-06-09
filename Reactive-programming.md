### The Reactive Manifesto  
**Responsive**: A reactive system should provide a rapid and consistent response time and hence a consistent quality of service.  
**Resilient**: A reactive system should remain responsive in case of random failures through replication and isolation.  
**Elastic**: Such a system should remain responsive under unpredictable workloads through cost-effective scalability.  
**Message-Driven**: It should rely on asynchronous message passing between system components.  

Systems built as **Reactive Systems** are more flexible, loosely-coupled and scalable. This makes them easier to develop and amenable to change. They are significantly more tolerant of failure & for unpredictable load and when failure does occur they meet it with elegance rather than disaster. Reactive Systems are highly responsive, giving users effective interactive feedback.  

**Reactive programming** is a programming paradigm where the focus is on developing **asynchronous** and **non-blocking** components in **Functional/Declarative programming** style. The core of reactive programming is a data stream that we can observe and react to, even apply back pressure as well. This leads to non-blocking execution and hence to better scalability with fewer threads of execution.  
reactive programming is an important step towards realizing a reactive system, but it's not everything!   

**Reactive Streams** is a community initiative (2013) to provide a standard for asynchronous stream processing with non-blocking backpressure. The objective here was to define a set of interfaces, methods, and protocols that can describe the necessary operations and entities. These interfaces are there to serve as an SPI (Service Provider Interface) — a unification layer for different Reactive Streams implementations.  
Since then, several implementations in multiple programming languages have emerged which conforms to the reactive streams specification. These include Akka Streams, Ratpack, and Vert.x to name a few.  

One of the initial objectives behind the reactive streams was to be eventually included as an official Java standard library.  As a result, the reactive streams specification is semantically equivalent to the **Java Flow library**, introduced in Java 9.  
4 interfaces of java.util.concurrent.Flow class  
1. a `Publisher<T>` is responsible for publishing elements of type `T` and provides a `subscribe` method for subscribers to connect to it.  
2. a `Subscriber<T>` connects to a Publisher, receives a confirmation via `onSubscribe`, then receive data via the `onNext` callbacks and additional signals via `onError` and `onComplete`.  
3. a` Subscription` represents a link between a` Publisher` and a `Subscriber`, and allows for backpressuring the publisher with `request` or terminating the link with `cancel`.  
4. a `Processor` combines the capabilities of a `Publisher` and a `Subscriber` in a single interface.  
**backpressure** a technique in which Subscriber requesting Publisher to provide only given amount of data which it can process.  

Popular frameworks to use for reactive programming in Java  
**RxJava** Reactive Extensions, Popularly known as ReactiveX, provide API for asynchronous programming with Observable streams. These are available for multiple programming languages and platforms, for Java it's known as RxJava.  
RxJava supports Reactive Streams since version 2.x with its Flowable base class (which implements Flow API, org.reactivestreams.Publisher), but it's a more significant set than Reactive Streams with several base class publishers like Observable, Flowable, Single, Maybe, Completable.  
**Observable** -> don't support backpressure. We should use it for sources that we merely consume and can't influence.  
**Flowable** -> backpressure-aware sources can be created.  
**Single** -> returns single event as response, not streaming response.  
**Maybe** -> special kind of Observable which can only emit zero or one item, and report an error if the computation fails at some point.  
**Completable** -> doesn't return response only signal indicating success or failure. _Represents a computation without any value but only indication for completion or exception._  

**Flowable BackpressureStrategy**  
`BackpressureStrategy.BUFFER` source will buffer all the events until the subscriber can consume them.  
`BackpressureStrategy.DROP` source will discard the events that cannot be consumed instead of buffering them. Newest elements might be discarded as well if subscriber can't keep up.  
`BackpressureStrategy.LATEST` source to keep only the latest events, thus overwriting any previous values if the consumer can't keep up.  
`BackpressureStrategy.ERROR` backpressure won't occur.  
`BackpressureStrategy.MISSING` source will push elements without discarding or buffering.  

**Reactor** reactive library, grounds-up based on the reactive streams specification, targeted towards building non-blocking applications on the JVM. It also happens to be the foundation of the reactive stack in the Spring ecosystem for Spring Webflux framework.  
Like Observable & Flowable in RxJava, reactor has Flux & Mono publishers (implements org.reactivestreams.Publisher).  
**Flux** is a Publisher that can emit 0 to N elements  
**Mono** can emit 0 to 1 element  
Note that nothing happens until a `Subscriber` actually subscribes to a `Publisher`.  
`Flux<String> fluxColors = Flux.just("red", "green", "blue");`  
`fluxColors.map(color -> color.charAt(0)).subscribe(System.out::println);`  

Similar kind of **Operators** are provided for RxJava, Reactor to create or to chain and perform other operations.  
**Creating a new sequence**	just, fromArray, fromIterable, fromStream, fromObservable  
**Transforming an existing sequence**	map, flatMap, startWith, concatWith  
**Peeking into a sequence**	doOnNext, doOnComplete, doOnError, doOnCancel  
**Filtering a sequence**	filter, ignoreElements, distinct, elementAt, takeLast  
**Handling errors**	onErrorReturn, onErrorResume, retry  
**Working with time**	elapsed, interval, timestamp, timeout, timer  
**Going back to the synchronous world**	block/blockingSingle, blockFirst/blockingFirst, blockLast/blockingLast, toIterable/blockingIterable
Multicasting a Flux to several Subscribers	publish, cache, replay

**Threading in RxJava/Reactor** is done with help of `Observables.subscribeOn(Schedulers)`/`Flowable.runOn(Schedulers)`/`Flux.subscribeOn(Schedulers)` - subscribeOn/runOn operator changes the behavior by specifying a different Scheduler on which the Observable/Flowable operators should execute. subscribeOn operator can be given in any place in the Observable chain & if there are multiple subscribeOn operators, it'll be ignored.  
`Observables.observerOn(Schedulers)`/`Flux.publishOn(Schedulers)` are like `subscribeOn` but only applicable for operators that follows this but subscribeOn will be applicable to all operators in chain.  
`Schedulers.newThread`/`Schedulers.single`  
`Schedulers.io`/`Schedulers.boundedElastic` threads are recycled and re-used, it's a good choice & good for io calls.  
`Schedulers.computation`/`Schedulers.parallel` should be equal to number of CPU cores, good for CPU intensive tasks.  
`Schedulers.from(Executor executor)`  


**Operators of Reactor**  
`map` Synchronous operation, should be used when you want to do the transformation of an object /data in fixed time.  
`Mono#map` takes a `Function` that transforms a value of type T into another value, of type R. That transformation is thus done imperatively and synchronously (eg. transforming a String into an URL instance). map will just block the thread thereby affecting the pipeline's async behavior.  
`flatMap` Asynchronous operation, should be used for non-blocking operations or in short anything which returns back Mono,Flux.  
`Mono#flatMap` takes a Function that transforms a value into another Mono. That Mono could represent some asynchronous processing, like an HTTP request. Transformation function inside Mono#flatmap should return a Publisher (Mono) for flatMap operator to subscribe to.  

```
Mono.just(Person("name", 12))
        .map { person -> EnhancedPerson(person, "id-set", "savedInDb") }
	.flatMap { person -> reactiveMongoDb.save(person) }
```
`concat` combines publishers in a sequential way. `Flux.concat(pub1, pub2).subscribe();`  
`merge` does't combines publishers in a sequential way. Interweaves the values. `Flux.merge(pub1, pub2).subscribe();`  
`zip/zipWith` agglutinates multiple sources together, i.e., waits for all the sources to emit one element and combines these elements into an output value (constructed by the provided combinator function). `Flux.zip(pub1, pub2, (val1, val2) -> val1 + "combine" + val2).subscribe();`  


**Use case that better suits for reactive implementation (propagation of change)** - John orders pizza, phones Bob, invites him to come, heads home, and gets his pizza delivered. But this time, he waits until Bob comes and only after that he turns the movie on. This is what the reactive approach is about. You wait till all async actions (changes) are completed and then proceed with further actions.  

Article explains the **evolution of Servlets from blocking to Async to Non-blocking to reactive** https://dzone.com/articles/understanding-spring-reactiveclient-to-server-comm  

### Spring WebFlux
**Why Reactive framework like Spring WebFlux?**  
Blocking calls in any program often result in critical resources just waiting for things to happen. These include database calls, calls to web services, and file system calls. If we can free up threads of execution from this waiting and provide a mechanism to circle back once results are available, it will yield much better resource utilization.  
This is what adopting the reactive programming paradigm does for us. While it's possible to switch over to a reactive library for many of these calls, it may not be possible for everything. Spring WebFlux provides reactive framework - non-blocking code with backpressure. It leverages the Reactor as its reactive library, WebClient for performing HTTP requests, Reactor Netty as Servlet container or server or HTTP client library & reactive spring data libraries for DB calls.  





### Java history for building Async or Reactive systems  
**Runnable** introduced in Java 1. When Runnable is executed, execution happens in separate thread. When execution is completed, thread is killed. To implement Runnable, implement run method of Runnable interface, pass implemented class to Thread and call start() method of Thread.  
`public class MyRunnableTask implements Runnable {`  
     `public void run() {`  
         `// do stuff here`  
     `}`  
`}`  
or in Java 8 way,  
`Runnable MyRunnableTask = () -> {`  
 `// do stuff here`  
`};`   

`Thread t = new Thread(new MyRunnableTask());`  
`t.start();`    
Problem with Runnable is, you can't have call back methods. Task in new thread is executed & destroyed.  

**Future** **Callable** introduced in Java 5  
Callable is used to get callbacks & is typically used with ExecutorService (ExecutorService is a JDK API that simplifies running tasks in asynchronous mode. Generally speaking, ExecutorService automatically provides a pool of threads (`Executors.newFixedThreadPool(10)` or `new ThreadPoolExecutor(...)` etc)and an API (`submit` or `execute`) for assigning tasks to it).  

`static class Task implements Callable<Integer> {`  
`@Override`  
`public Integer call() {`  
`// do stuff here`  
`}`  
or in Java 8 way,  
`Callable<Integer> callableTask = () -> {`  
`// do stuff here`  
`};`  

`ExecutorService service = Executors.newFixedThreadPool(10);`  
`Future<Integer> future = service.submit(new Task());`  
`Integer result = future.get(); // blocking`  

Problem with Future is, as soon as you call future.get(), main thread becomes blocking.  

**CompletableFuture** is introduced in Java8  
with CompletableFuture, you can make your call Async, write code in functional programming style, which helps in chaining operations and have methods to call when there is error, success or other useful operations like join, merge, zip, etc.  
`CompletableFuture.allOf(operation1, operation2, operation3).join()` this waits for all parallel calls to be completed.  
`CompletableFuture.handle()` for exception handling  
`CompletableFuture.supplyAsync(() -> operation())`  
 `.thenApply(() -> operation())`  
 `.thenApply(() -> operation())`  
 `.thenAccept(() -> operation()) or  .thenCompose(() -> operation())` chaining operations  

