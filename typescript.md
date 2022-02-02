## Typescript
Typescript compiler (`tsc`) compiles type script code to java script. `tsc` is the command to compile typescript files. <br>
`tsconfig.json` can define key-value pair values on how typescript compiler should work like should it be strict with types, what files to include/exclude for compilation, etc. <br>

## Data types from Typescript<br>
* Enum
* Void
* Any
* Never
* Null
* Undefined

Strict type checking <br>
Type Union <br>
Type inference <br>
Type Assertions <br>

**Use only let & const. Don't use var variable unless required.**

## Functions
`function(param1: string, param2: number): string {}` <br> If no type is specified, Any will be considered implicitly & if no value is passed, it's default to undefined type/value. <br>
`function(param1: string, param2?: number): void {}` indicates optional parameter. If value is not passed to param2, value undefined will be assigned. <br>
`function(param1: string, param2: number = 22): string {}` assigning default value to param2. <br>

**Arrow function** <br>
`const returnValuefromFunc = singleParam => oneLineExpression;` <br>
`const returnValuefromFunc = (singleParam) => oneLineExpression;` <br>
`const returnValuefromFunc = (singleParam) => {return oneLineExpression};` <br>
`const funcVar = (value: string) => string;` any function adhering to definition of variable can be assigned. Ex: `funcVar = returnValuefromFunc;` <br>


## Interface & Class
**Interface** <br>
Useful to use when we have just properties with no behaviour. <br>
Different classes implementing interface can add their own implementation. <br>

When interface is compiled to javascript (by typescript), nothing is created because they are just used by the compiler to type check your code at compile time (development time construct). To make sure implementation meets the criteria set in interface. <br>

**Class** <br>
is similar to Java with access specifiers, constructors, static members, usage of new keyword to create variables, etc
Extend and implement keywords are similar to Java as well. <br>


