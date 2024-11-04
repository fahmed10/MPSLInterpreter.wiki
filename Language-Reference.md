# Introduction

MPSL is a dynamically typed, high-level programming language designed for use as a scripting language. This language reference will contain all of the features of MPSL, along with examples to help you understand how to use them.

**NOTE: This page is not yet completed, so some features of the language may be missing.**

Hello World in MPSL:
```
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
```
var x
37 -> var num
```

# Strings

String literals are created by enclosing their value in double quotes. MPSL supports interpolated strings, which can be created by starting them with the @ character. Anything enclosed in curly brackets in an interpolated string will be treated as code. Curly brackets in an interpolated string can be doubled to escape them.
```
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
```
fn @add x, y {
    x + y
}

# Returns 4
@add 2, 2
```
Functions can also be declared with an arrow:
```
fn @add x, y => x + y
```
You can explicitly return from a function by using the break keyword:
```
fn @test_value value {
    if value <= 5 {
        break
    }

    "Greater than 5" -> break
}
```