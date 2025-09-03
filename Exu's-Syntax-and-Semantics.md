Exu is a statically- and strongly- typed general-purpose programming language with functional and object-oriented features.

## Types

Exu's types are categorized into **primitive** and **compound** types

### Primitives

**Numerics** - These refer to 64-bit floating point numbers. Numerics are denoted by the `num` keyword.

**Strings** - These refer to string literals. String literals must be enclosed by quotations `""`. Strings are denoted by the `str` keyword.

**Booleans** - These refer to boolean values *(true/false)*. Booleans are denoted by the `bool` keyword.

### Compounds

Compound types in Exu can hold multiple primitive or compound types.

**Functions** - These refer to first-class functions. Functions are denoted by the ff. keyword pattern: `fn(<params>)-><return_type>`. `<params>` is a comma-separated sequence of the function's parameters' types. The order of parameter types must match with the order of the function's parameters. `<return_type>` refers to the type of the value returned by the function.

## Expression Statements

Expression statements are declared by the following syntax:

```
<expression>;
```

where `<expression>` is a single expression.

## Expressions

Expressions in Exu are classified into **arithmetic**, **comparison**, **logical**, and **calls**. Some expressions can be chained together as long as it satisfies the expected type of the operands. This wiki will not go into detail how each expression works as they work just like how each expression works in the majority of existing programming languages, thus you can assume that the expression works how you expect it to work.

### Arithmetic

Arithmetic expressions can be chained by other expressions. Arithmetic expressions in Exu support the following operators:

**Addition** - The `+` infix operator can be used to create an addition expression. This operator can be used between two numerics and two strings *(to perform string concatenation)* to produce a numeric and a string respectively.

**Subtraction** - The `-` infix operator can be used to create a subtraction expression. This operator can be used between two numerics to produce a numeric.

**Multiplication** - The `*` infix operator can be used to create a multiplication expression. This operator can be used between two numerics to produce a numeric.

**Division** - The `/` infix operator can be used to create a division expression. This operator can be used between two numerics to produce a numeric.

**Negation** - The '-' prefix operator can be used to create a negation expression. This operator can be used on a numeric to produce a numeric.

Arithmetic expressions can be chained by other expressions. 

### Comparison

Comparison expressions in Exu support the following operators:

**Less than** - The `<` infix operator can be used to create a less than expression. This operator can be used between two numerics to produce a boolean.

**Less than or equal to** - The `<=` infix operator can be used to create a less than or equal to expression. This operator can be used between two numerics to produce a boolean.

**Greater than** - The `>` infix operator can be used to create a greater than expression. This operator can be used between two numerics to produce a boolean.

**Greater than or equal to** - The '>=' infix operator can be used to create a greater than or equal to expression. This operator can be used between two numerics to produce a boolean.

**Equals** - The `=` infix operator can be used to create an equals expression. This operator can be used between two values of any type to produce a boolean.

**Not equals** - The `!=` infix operator can be used to create a not equals expression. This operator can be used between two values of any type to produce a boolean.

Comparison expressions can be chained by other expressions.

### Logical

Logical expressions in Exu supports the following operators:

**And** - The `&` infix operator can be used to create an and expression. This operator can be used between two booleans to produce a boolean.

**Or** - The `|` infix operator can be used to create an or expression. This operator can be used between two booleans to produce a boolean.

**Not** - The `!` prefix operator can be used to create a not expression. This operator can be used on a boolean to produce a boolean.

Logical expressions can be chained by other expressions.

### Call

Call expressions are declared by the parentheses operators `()`. This call operator can only be applied to an identifier, which includes *variable* and *entity field* identifiers. Expressions can be passed as arguments to the parentheses.

## Comments

The `#` operator can be used to mark a comment.

```
# This is a comment
```

## Variable Declaration and Assignment

Variables in Exu are declared by the following syntax:

```
let <type> <identifier>; # e.g. let str name;
```

where `let` is a keyword to signify a variable declaration, `<type>` denotes the value type the variable binds to, and `<identifier>` refers to the variable's name.

Exu also supports variable initialization by the following syntax:

```
let <type> <identifier>: <expression>; # e.g. let str name: "rokkunbruv";
```

where `<expression>` is the expression to which the variable binds to upon initialization. The assignment operator `:` is used to bind the initializer expression to the variable.

Variables in Exu *cannot be redeclared or reinitialized*. However, they can be assigned and reassigned using the assignment operator as shown by the following syntax below:

```
<identifier>: <expression>; # e.g. name: "rocky";
```

Assignments are statements in Exu, which means that variables *cannot be assigned in the middle of an expression*.

```
1 + a: 2; # SYNTAX ERROR
```

## Blocks

Blocks are statements denoted by curly braces `{}`. Blocks enclose multiple statements together and creates a new scope around them.

```
# This block has its own inner scope
{
    # Statements...
}
```

## Conditionals

A conditional statement is expressed by the following syntax:

```
if (<condition>) then {
   # do this if condition is true
}
```

where `<condition>` is an expression that **must evaluate to a boolean**.

An optional else block may be added after the then block as follows:

```
if (<condition>) then {
    # do this if condition is true
} else {
    # do this if condition is false
}
```

## Loops

As of now, Exu supports `while` loops. `while` loops are expressed by the following syntax:

```
while (<condition>) do {
    # loop body...
}
```

where `<condition>` is an expression that **must evaluate to a boolean**.

## Functions

Functions in Exu are first-class, which means that Exu supports higher-order functions, functions as arguments, and function binding to a variable. Functions in Exu can be declared in two different ways:

1. When declaring a function in the **global scope**, the function is declared as such:

```
fn <name>(<params>) -> <return_type> {
    # Function body here...
}
```

where `<name>` is the function's name, `<params>` is the function parameters, and `<return_type>` is the expected return type of the function.

Similarly, a function with no return value is declared as such:

```
fn <name>(<params>) {
    # Function body here...
}
```

2. When declaring a function in the **local scope**, that is the function is declared within a global function body, the function is declared as such:

```
let <name>: fn(<params>) -> <return_type> {
    # Function body here...
};
```

Similarly, a function with no return value is declared as such:

```
let <name>: fn(<params>) {
    # Function body here...
};
```

Since functions are treated as values in Exu, they can be assigned to a variable given that they hold the type of the function to be assigned to.

```
# Function "func" is declared and initialized
let func: fn() {};

# Variable "var" is declared
let fn() var;

# Function "func" is assigned to the variable "var"
var: func;
```

### Global vs Local Functions

Global and local functions in Exu are pretty much similar, except for one difference. Global functions in Exu are **immutable**, which means identifier bindings of global functions cannot be reassigned *(even if the type of the reassigned function shares the same type as the global function)*.

```
fn globalFunction() {
    # Global function body...
}

fn main() {
    let fn()->None localFunction: fn() {
        # Local function body...
    };

    globalFunction: localFunction; # Throws an error
}
```

### Main Function

All Exu source code files must have a global `main` function. The code you want to be executed are expected to be in the main function body. The main function is automatically executed by the interpreter upon running the source file.

This `main` function does not take any parameters and does not return a value. Hence, the main function has the type `fn()->None`. If this type is not satisfied, the interpreter will throw an error.

## Entities

TODO

## Entity Actions

TODO

## Note on Identifiers

An identifier can only be mapped or used on a single object *(variable, function, entity, etc.)*. The interpreter will throw an error if an identifier is used more than once.

## The Global Scope

The global scope is expected to consist of global function declarations, entity declarations, and action declarations. All declared globals can be accessed anywhere in the source code. That means that the order of declaration of your globals does not matter.

```
fn main()
    func(); # This won't throw an error
}

fn func() {}
```