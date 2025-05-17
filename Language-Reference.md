## Introduction

MPSL is a dynamically typed, high-level programming language designed for use as a scripting language. This language reference will contain all of the features of MPSL, along with examples to help you understand how to use them. Additional example programs can be found in the [tests](https://github.com/fahmed10/MPSLInterpreter/tree/main/MPSLInterpreter/tests) directory of the interpreter.

> [!IMPORTANT]  
> This page is not yet complete, so some features of the language may be missing.

Hello World in MPSL:
```r
@print "Hello World"
```

## Comments

MPSL uses the # character for line comments, and ## for block comments.
```
# This is a line comment
##
This is a
block comment
##
```

## Variables

Variables in MPSL can be defined with the var keyword, with or without an initializer. If a variable is not initialized, its default value is null.
```r
var x
37 -> var num
100 -> num
```

The current value of a variable can be accessed in the assigning expression with the @ character:
```r
0 -> var counter
@ + 1 -> counter # Sets counter to 1 (increments it)
"test string" -> var str
@replace @, "t", "1" -> str # Sets str to "1es1 s1ring"
```

## Strings

String literals are created by enclosing their value in double quotes. MPSL supports interpolated strings, which can be created by starting them with the @ character. Anything enclosed in curly brackets in an interpolated string will be treated as code. Curly brackets in an interpolated string can be doubled to escape them.
```r
"user" -> var name
@"Hello, {name} {{ }}" -> var result
@print result
```
Output:
```
Hello, user { }
```

## Numbers

All numbers in MPSL are double-precision floating point numbers.
```r
@print 2 / 3 # Prints 0.6666666666666666
```

## Literal Keywords

There are three literal keywords in MPSL: `true`, `false`, and `null`.

## Arrays

Arrays in MPSL are defined with square brackets:
```r
[1, "test", 2] -> var test_array
```

Arrays are indexed using square brackets as well:
```r
[1, "test", 2] -> var test_array
@print test_array[0] # Prints 1
```

## If Statements

If statements are declared as follows in MPSL:
```r
if CONDITION {
    ...
}
```

For example:
```r
5 -> var value

if value < 2 {
    @print "Value is less than 2"
} else if value = 5 {
    @print "Value equals 5" # This line will be executed
} else {
    @print "No conditions matched"
}
```

Note the use of a single equals sign '=' to check for equality. If statements can have any number of `else if` blocks, and optionally, an `else` block. The above if statements can also be written like this, using arrows for single-line blocks instead of curly braces:
```r
if value < 2 => @print "Value is less than 2"
else if value = 5 => @print "Value equals 5"
else => @print "No conditions matched"
```

## While Loops

While loops are declared as follows in MPSL:
```r
while CONDITION {
    ...
}
```

For example:
```r
5 -> var value

while value < 10 {
    @ + 1 -> value
    @print value
}
```

Output:
```
6
7
8
9
10
```

## Boolean Operators

MPSL supports three boolean operators: `!` (negation), `&` logical AND, and `|` logical OR.

For example:
```r
@print true & false # Prints False
@print true | false # Prints True
@print (!false) # Prints True
```

## Functions

All functions in MPSL must start with an @ character. MPSL comes with many built-in functions, but user-defined functions can be created with the fn keyword. Functions implicitly return the value of the last expression in their body.
```r
fn @add x, y {
    x + y
}

# Returns 4
@add 2, 2
```
Functions can also, like all statements which require a block, be declared with an arrow:
```r
fn @add x, y => x + y
```
You can explicitly return from a function by using the break keyword. Assigning to the break keyword will return that value from the function:
```r
fn @test_value value {
    if value <= 5 {
        break
    }

    "Greater than 5" -> break
}
```