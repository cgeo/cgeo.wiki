C:geo allows the user to define formulas and associate them with variables. This can be used to calculate e.g. waypoint coordinates or other values needed to complete mysteries or multis in the field.

The allowed formula syntax is adjusted to common geocaching needs and is explained in this page.

# Examples

For introducing here are some valid example formulas:

* `2*2+3` will evaluate to `7`
* `2*(2+3)` will evaluate to `10`
* `3*sin(90)` will evaluate to `3`
* `4+length('test')` will evaluate to `8`
* `rot13('abc')` will evaluate to `'nop'`
* `A + A*2` with `A=3` will evaluate to `9`
* `AA(A+1)` with `A=3` will evaluate to `334`
* `$AA(A+1)` with `A=3` and `AA=24` will evaluate to `244`

# Value types and literals

The formula syntax supports three types of values:

Type | Description | Literal syntax | Example
---|---|---|---
Decimal | Number with decimal places | use digits with decimal point | `3.14`
Integer | Number without decimal places | use digits | `1234`
String | Text | surround value with `'`, type `''` in literal to use `'` itself | `'test'`

Typing is loose, in general formula evaluation will try to fit given values as best as possible.

# Numeric operators

Normal operators like `+` or `-` may be used as you would expect. Mathematical precedence rules apply, parenthesis may be used to give higher precedence. All numeric operators work on both decimals and integers.

Operator | Meaning | Example
---|---|---
`+` | plus operator | `2.3 + 4` evaluates to `6.3`
`-` | minus operator. May also be used to negate a number | `2.3-4` evaluates to `-1.7`, `-(2.3-4)` evaluates to `1.7`
`*` | multiply operator | `3*4` evaluates to `12`
`/` | division operator, uses decimal division | `5/2` evaluates to `2.5`
`%` | modulo operator, uses decimal modulo | `2.5%0.3` evaluates to `0.1`
`^` | power operator | `3^3` evaluates to `27`
`!` | factorial operator | `4!` evaluates to `24`

# Functions

Functions all start with a letter, contain only letters and digits and have a directly attached parameter list in parenthesis. Multiple parameters are separated using `;`.

An example for a two-parameter function call is `rot('test'; 13)`.

The following functions are defined

Function | Description | Parameter1 | Parameter 2 | Example
---|---|---|---|---
`sqrt`|calculates square root of given parameter|numeric parameter|-|`sqrt(9)` evaluates to `3`
`sin`/`cos`/`tan` | calculates sinus/cosinus/tangens of given parameter | numeric parameter in degree(!)| - | `sin(90)` evaluates to `1`
`abs`| calculates absolute value | numeric parameter | - | `abs(-34)` evaluates to `34`
`round`| rounds decimal values mathematically | value to round | - | `round(4.6)` evaluates to `5`
`checksum`| calculates checksum of given numeric value | positive integer | - | `checksum(345)` evaluates to `12`
`ichecksum`| calculates iterative checksum of given numeric value | positive integer | - | `ichecksum(345)` evaluates to `3`
`lettervalue`| calculates lettervalue of given string value | string | - | `lettervalue('test')` evaluates to `64`
`rot`| calculates rotated string of given string value | string | count to rotate by | `rot('abc'; 1)` evaluates to `'bcd'`
`rot13`| calculates rotated-13 of given string value | string | - | `rot13('abc')` evaluates to `'nop'`

# Variables

All alpha values which can't be evaluated to function names are considered to be variables. When a formula containing variables is evaluated, it needs to be given a value for each of the contained variables in order to be correctly evaluated.

Variable names are case sensitive. E.g. a variable `a` is different from a variable `A`.

Variable names should be prepended with `$`. For example, a variable named `Test` is referenced using expression `$Test`.

Special support is given for one-letter-variables: all single-letters are considered to be a variable, regardless of whether they are prepended with `$` or not.

For example, the formula `A + $A * $Test -t` uses three variables named `A`, `Test` and `t`. The variable `A` is used in two places. Assuming `A=2`, `Test=3` and `t=1`, the example formula would evaluate to `7`.

# Concatenations

If multiple expressions are concatenated directly after another with no separating operator, values are concatenated to a consecutive number. This only works if all expressions are positive integers.

Concatenatable expressions include integer digits, variables and expressions in parenthesis.

For example, the formula `AA(A+4)55$Test3` contains two variables `A` and `Test`. Assuming `A=9` and `Test=70`, it would evaluate to `991355703`.



