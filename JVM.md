
### class loader - loads classes to runtime memory  
**loading phase**
* bootstrap class loader (jre/lib folder) - RT.jar
* extension class loader (jre/lib/ext folder) (called platform class loader in java 11)
* application class loader - class files

command:
java -cp folder:jar_files

**linking phase**
* verify - verifies if classes are fine
* prepare - allocates memory and assign default values
* resolve - symbolic references are replaced with actual references

**initialisation phase**  
static variables are assigned with actual values and executes static initialisers  


### RUN time memory/data areas
* Method area - class level data (static var)
* Heap memory - objects and instance variables
* Stack memory - local var, operand stack, frame data
* PC Register - current executing instructions
* Native method stack - native method information

### Execution engine
* interpreter - reads class files (byte code) and executes it. If method is called multiple times, it interprets each time again and again.
* JIT compiler - compiles byte code to native code. native code will be used directly for repeated calls.
1. intermediate code generator
1. code optimizer
1. target code generator - converts intermediate code to native machine code.
1. profiler - responsible for finding hotspots (methods which are called repeatedly).

* garbage collector
* java native method interface

