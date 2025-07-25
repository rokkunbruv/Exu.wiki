Exu is a statically-typed general-purpose programming language with functional and object-oriented features.

## Types

Exu's types are categorized into **primitive** and **compound** types

### Primitives

**Numerics** - These refer to 64-bit floating point numbers. Numerics are denoted by the `num` keyword.

**Strings** - These refer to string literals. Strings are denoted by the `str` keyword.

**Booleans** - These refer to boolean values *(true/false)*. Booleans are denoted by the `bool` keyword.

### Compounds

Compound types in Exu can hold multiple primitive or compound types.

**Functions** - These refer to first-class functions. Functions are denoted by the ff. keyword pattern: `fn(<params>)-><return_type>`. `<params>` is a comma-separated sequence of the function's parameters' types. The order of parameter types must match with the order of the function's parameters. `<return_type>` refers to the type of the value returned by the function.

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

### Comparison expressions

Comparison expressions in Exu support the following operators:

**Less than** - The `<` infix operator can be used to create a less than expression. This operator can be used between two numerics to produce a boolean.

**Less than or equal to** - The `<=` infix operator can be used to create a less than or equal to operator. This operator can be used between two numerics to produce a boolean.

**Greater than** - The `>` infix operator can be used to create a greater than operator. This operator can be used between two numerics to produce a boolean.

**Greater than or equal to** - The '>=' infix operator can be used to create a greater than or equal to operator. This operator can be used between two numerics to produce a boolean.

**Equals** - The `=` infix operator can be used to create an equals operator. This operator can be used between two values of the same type to produce a boolean

Comparison expressions can be chained by other expressions. 