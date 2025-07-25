Exu is a statically-typed general-purpose programming language with functional and object-oriented features.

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

TODO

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

TODO

## Procedures

Procedure are non first-class functions. They are expressed by the following syntax:

```
proc <identifier>(<params>) {
   # Procedure contents...
}
```

where `<identifier>` is the name of the procedure and `<params>` are comma-separated sequence of the procedure's parameters. Each parameter is denoted by the following syntax:

```
<type> <param-name>
```

Procedures may optionally return a value. In which case, it must specify a return type with the following syntax:

```
proc <identifier>(<params>) -> <return_type> {
    # Procedure contents...
}
```

When a return type is explicitly stated, the procedure must have a return statement denoted as such:

```
ret <return-expression>;
```

Failing to return a value when the return type is explicitly declared will throw an error.

```
# SYNTAX ERROR
proc procedure() -> num {
    1 + 1;
}
```

Similarly, any return type mismatches or returning a value when the return type is not explicitly declared will also throw an error.

```
# SYNTAX ERROR
proc procedure1() -> num {
    ret "string";
}

# SYNTAX ERROR
proc procedure2() {
    ret "string";
}
```

Procedures are declared in the global scope. This means that procedures cannot be declared inside blocks or procedure bodies.

### Main Procedure

Each source file must contain a `main` procedure. The main procedure will contain statements to be executed by the interpreter as the main procedure will be automatically called upon execution. The `main` procedure must not accept any parameters and return a value.

```
# VALID
proc main() {
   # Code to be executed by the interpreter
}

# INVALID
proc main(num args) -> num {
   # Code to be executed by the interpreter
}
```

*Note: In the REPL interface, the user cannot declare procedures as the environment is enclosed by an implicit main procedure.*

## Functions

TODO

## Entities

TODO

## Entity Actions

TODO