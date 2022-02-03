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

## Modules
Modules are used to extract/separate code and are put into separate directory or js/ts files. <br>
**Advantages**: Encapsulation, Reusability, can create higher-level abstractions (for easier code readability/maintainability). <br>
Modules contains variable, function, class etc can be re-used through export, import keywords <br>
Modules are imported through relative(./ or /, etc) or non-relative(without . or / and compiler search for these dependencies in node_modules dir) imports. <br>
Multiple attributes/fields can be exported/imported in single line using '{}' and can create alias using 'as' keyword. <br>


## Type declaration/definition files
Type declaration files are wrapper around javascript libraries. To declare types for var, functions and other constructs in the library. This helps `tsc` to make sure library is used correctly. Can avoid run time problem as these are found at compile time.
Extension: name.d.ts
Naming convention: @types/lib-name

## Generics
similar to Java


