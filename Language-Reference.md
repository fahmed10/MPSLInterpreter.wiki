# Introduction

MPSL is a dynamically typed, high-level programming language designed for use as a scripting language. This language reference will contain all of the features of MPSL, along with examples to help you understand how to use them.

**NOTE: This page is not yet completed, so some features of the language may be missing.**

Hello World in MPSL:
```r
@print "Hello World"
```

# Comments

MPSL uses the # character for line comments, and ## for block comments.
```
# This is a line comment
##
This is a
block comment
##
```

# Variables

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

# Strings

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

# Functions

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
You can explicitly return from a function by using the break keyword:
```r
fn @test_value value {
    if value <= 5 {
        break
    }

    "Greater than 5" -> break
}
```