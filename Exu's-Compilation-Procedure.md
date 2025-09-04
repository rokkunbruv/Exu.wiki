This implementation of the Exu interpreter is a bytecode interpreter.

A list of the full instruction set a standard Exu interpreter uses is specified [here](https://github.com/rokkunbruv/Exu/wiki/Exu's-Instructions-Set).

# Memory Representation in Exu

ExVM uses three memory models: **register file**, **heap**, and **stack**.

## Register File

The register file stores all the defined states in the current scope.

### Register Slot Convention

TODO

## Heap

The heap typically stores all defined objects.

## Stack

The stack has two primary uses

- It stores all the states of the outer scopes.
- In a functionn/action call, it stores a ExVM program counter where the ExVM will continue executing after exiting the call.

# Compiler States

A standard implementation of the Exu compiler uses the following states during the compilation process:

- `curr_reg` - This is a pointer to the register in the ExVM register file currently selected.
- `curr_addr` - This is 

# Compile Context

A **compile context** keeps track of a collection of flags that alters compilation procedures throughout the compilation process. They are set according to the current context of compilation.

## Context Flags

- `enable_save_upvalues` - When enabled, a block is able to keep track of any upvalues to the compiler's upvalue list. By default, this is set to `false`.
- `enable_generate_scope` - When enabled, a block is able to enclose itself into a new scope. By default, this is set to `true`.

## Context Modes

Context modes are compiler context methods that can trigger multiple flags at once.

### `local_fn_mode`

This is set when compiling local functions. This mode sets the following flags:

- `enable_save_upvalues` to `true`
- `enable_generate_scope` to `false`

# Compilation Procedure

This specifies how different features of Exu will be compiled according to its standard implementation.

## Compiling Expressions

### Values

A value, treated as immediate, is loaded to `curr_reg`. `curr_reg` then moves to the next available register.

### Identifiers

Identifiers are first checked if they are defined. If an identifier is not defined, an error will be thrown.

**Local variables**

If the identifier has been declared, move the value stored in the register where the identifier is declared to `curr_reg`.

**Upvalues**

TODO

`curr_reg` then moves to the next available register.

### Binary Expressions

This procedure is generalized to all arithmetic, comparison, and logical binary expressions.

The left- and right- hand expressions are first compiled, with the left-hand expression evaluated first. The values produced by the left- and right- hand expressions are stored in `curr_reg - 2` and `curr_reg - 1` respectively. The binary operation will be performed on the values stored in these registers and the resulting value is stored in `curr_reg - 2`. Since the value stored in `curr_reg - 1` is not needed anymore, `curr_reg` will be moved to that register.

### Negation Expressions

The inner expression is first compiled. The value produced by the inner expression, which is to be negated, is assumed to be stored in `curr_reg - 1`. An immediate value of 2 will be loaded to `curr_reg`. The values stored in `curr_reg` and `curr_reg - 1` will be multiplied and stored in `curr_reg`. This newly multiplied value is then multiplied by the value stored in `curr_reg - 1` and the resulted value is stored in `curr_reg - 1`.

### Not Expressions

The inner expressions is first compiled. The value produced by the inner expression is assumed to be stored in `curr_reg - 1`. The not operation is performed on this value and its result will be stored in `curr_reg - 1`.

### Calls

The argument expressions are first compiled in sequence. All local values stored in the register file, with the exception of the argument values, are added to the ExVM stack. The callee object is moved at `START_REGISTER` followed by its argument values. The current ExVM program counter will be pushed to the stack with an offset of 2 to skip the instruction that jumps to the body of the callee. Upon exiting the call, the local values will be loaded back from the stack to where they were originally arranged in the register file. If a callee returns a value, the returned value in `RETURN_REGISTER` will be moved to `curr_reg`.

## Compiling Statements

### Expressions

The expression will be compiled. The value produced by the expression is expected to be stored at `curr_reg - 1`. Since values produced by expression statements are automatically discarded, `curr_reg` will be moved to the register of the recently produced local value.

### Assignment

The expression to be assigned will be compiled first. The value of this expression is expected to be stored at `curr_reg - 1`. Then, the variable to be assigned will be checked if it is defined. If it is not defined, an error will be thrown. The value produced by the expression will be moved to the register associated by the assigned variable.

### Blocks



### Return

### Println

### If

### While

## Compiling Declarations

### Variables

### Local Functions

### Global Functions



