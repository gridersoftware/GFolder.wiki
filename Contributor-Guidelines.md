G-Folder is written in C# on Microsoft .Net Framework 4 Client Profile. Please stick to this framework and language.

## Comments
Comments are expected in long methods that are not immediately obvious in their functionality. XML comments may also be expected ahead of public (and sometimes non-public) methods whose function cannot be easily determined by name.

## Formatting
Try to limit your lines to less than 100 columns wide. If you exceed amount significantly, place a line break at an appropriate location.

Each line should contain only one statement. Exceptions to the rule include short if-statements that result in a return.

Curly brackets should ***ALWAYS*** be on their own line. Code that violates this rule WILL NOT be accepted.

All code (with the exception of auto-implemented properties) should use [Allman style indentation] (https://en.wikipedia.org/wiki/Indent_style#Allman_style).

## Naming Conventions
If a namespace is used more than once, please include it with the `using ` keyword. This will reduce line length and complexity.

***DO NOT*** use the `var` keyword except for LINQ statements. Code that violates this rule WILL NOT be accepted.

Fields should be named in camelCase, while other code should be in Pascal case. We follow the same rules as described [by Microsoft] (https://msdn.microsoft.com/en-us/library/x2dbyw72(v=vs.71).aspx) for name capitalization.

Interfaces always begin with an I. If you have two interfaces with the same name, but one is generic, end the generic's file name with `_generic.cs`, or include the two interfaces in the same code file (as long as the file does not exceed 200 lines).

## Other Rules
Please use a `for` loop instead of a `foreach` loop whenever possible. This is for speed purposes.