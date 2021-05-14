### The Reactive Manifesto  
**Reactive systems** are Responsive, Resilient, Elastic & Message Driven.  
Systems built as Reactive Systems are more flexible, loosely-coupled and scalable. This makes them easier to develop and amenable to change. They are significantly more tolerant of failure and when failure does occur they meet it with elegance rather than disaster. Reactive Systems are highly responsive, giving users effective interactive feedback.  

**Reactive programming** is a programming paradigm that deals with asynchronous data streams (sequences of events) and the specific propagation of change, which means it implements modifications to the execution environment (context) in a certain order.  
**specific propagation of change** - John orders pizza, phones Bob, invites him to come, heads home, and gets his pizza delivered. But this time, he waits until Bob comes and only after that he turns the movie on. This is what the reactive approach is about. You wait till all async actions (changes) are completed and then proceed with further actions.  

### Java support to build Reactive system  
**Runnable** introduced in Java 1. When Runnable is executed, execution happens in separate thread. When execution is completed, thread is killed. To implement Runnable, implement run method of Runnable interface, pass implemented class to Thread and call start() method of Thread.  
`public class MyRunnableTask implements Runnable {`  
     `public void run() {`  
         `// do stuff here`  
     `}`  
`}`  
`Thread t = new Thread(new MyRunnableTask());`  
`t.start();`    
Problem with Runnable is, you can't have call back methods. Task in new thread is executed & destroyed.  

**Future** **Callable** introduced in Java 5  
Callable is used to get callbacks & is typically used with ExecutorService.  
`ExecutorService service = Executors.newFixedThreadPool(10);`  
`Future<Integer> future = service.submit(new Task());`  
`Integer result = future.get(); // blocking`  

`static class Task implements Callable<Integer> {`  
`@Override`  
`public Integer call() {`  
`// do stuff here`  
`}`  
Problem with Future is, as soon as you call future.get(), main thread becomes blocking.  

**CompletableFuture** is introduced in Java8  
with CompletableFuture, you can make your call Async, write code in functional programming style, which helps in chaining operations and have methods to call when there is error, success or other useful operations like join, merge, zip, etc.  
`CompletableFuture.allOf(operation1, operation2, operation3).join()` this waits for all parallel calls to be completed.  
`CompletableFuture.handle()` for exception handling  
`CompletableFuture.supplyAsync(() -> operation())`  
 `.thenApply(() -> operation())`  
 `.thenApply(() -> operation())`  
 `.thenAccept(() -> operation()) or  .thenCompose(() -> operation())` chaining operations  




RxJava
Spring Reactor