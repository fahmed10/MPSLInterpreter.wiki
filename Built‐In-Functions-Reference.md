## Introduction

MPSL comes with a set of built-in functions which can be called from anywhere in MPSL code. This page contains information about all built-in functions in MPSL.

> [!IMPORTANT]  
> This page is not yet complete, so some functions in the language may be missing. All built-in functions can be seen as implemented in the interpreter's code [here](https://github.com/fahmed10/MPSLInterpreter/blob/main/MPSLInterpreter/BuiltInFunctions.cs).

## @read_file `path`

Reads the file at the given path, returning its content as a string.

## @regex_matches `str`, `pattern`

Takes a string `str` and a regular expression pattern, and returns all matches in string `str` as an array of strings.