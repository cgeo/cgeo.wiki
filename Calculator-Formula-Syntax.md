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
* `$hello + 1` with variable `hello=24` will evaluate to `25`
* `$hello(A+1)` with `A=3` and `hello=24` will evaluate to `244`
* `${hello}8A` with `A=3` and `hello=24` will evaluate to `2483`

# Value types and literals

The formula syntax supports three types of values:

Type | Description | Literal syntax | Examples
---|---|---|---
Decimal | Number with decimal places | use digits with decimal point or comma | `3.14`, `-3.14`, `3,14`
Integer | Number without decimal places | use digits | `1234`, `-3`
String | Text | surround value with `'` or `"`, type `''`/`""` in literal to use `'`/`"` itself | `'test'`, `"test"`, `"He said ""yes""!"`

Typing is loose, in general formula evaluation will try to fit given values as best as possible.

# Numeric operators

Normal operators like `+` or `-` may be used as you would expect. Mathematical precedence rules apply, parenthesis may be used to give higher precedence. All numeric operators work on both decimals and integers.

Operator | Meaning | Example
---|---|---
`+` | plus operator | `2.3 + 4` evaluates to `6.3`
`-` | minus operator. May also be used to negate a number | `2.3-4` evaluates to `-1.7`, `-(2.3-4)` evaluates to `1.7`
`*` | multiply operator | `3*4` evaluates to `12`
`/` or `:` | division operator, uses decimal division | `5/2` evaluates to `2.5`
`%` | modulo operator, uses decimal modulo | `2.5%0.3` evaluates to `0.1`
`^` | power operator | `3^3` evaluates to `27`
`!` | factorial operator | `4!` evaluates to `24`

# Relational operators and the if-function

Relational operators like `<` or `==` can be used to compare two values with each other. In general, such an operation will return the value 1 if the comparison yields true and the value 0 if it yields false. For example, the expression `3 < 4` will compute to the value `1`.

Relational operators are expecially used in the `if` function. This function evaluates its first parameter. If this parameter is true (means: has a value > 0 or is a non-empty string) then it returns its second parameter. Else, and if it has a third parameter, the third parameter is returned.

The if function accepts any number of parameters and interprets them in a `if-then-if-then-if-then-...-else` cascade. For example, if the function is given 5 parameters then:
* if the first parameter is true, then the second is returned
* else if the third parameter is true, then the fourth parameter is returned
* else the fifth parameter is returned

For examples `if(A==5;50;A==4;40;30)` will evaluate to `50` if `A=50`, to `40` if `A=4` and to `30` for any other value of `A`.

Relational Operator | Meaning | Example
---|---|---
`==` | checks for equality | `2==2` evaluates to `1`
`<>` | checks for inequality. | `3<>2` evaluates to `1`
`<` | is less than | `3<4` evaluates to `1`
`<=` | is less or equal than | `3<=3` evaluates to `1`
`>` | is greater than | `5>4` evaluates to `1`
`>=` | is greater or equal than | `5>=5` evaluates to `1`

# Functions

Functions all start with a letter, contain only letters and digits and have a directly attached parameter list in parenthesis. Multiple parameters are separated using `;`.

An example for a one-parameter function call is `sin(90)`. An example for a two-parameter function call is `rot('test'; 13)`.

The following functions are defined:

Function | Synonyms | Description | Parameter1 | Parameter 2 | Example
---|---|---|---|---|---
`sqrt`|-|calculates square root of given parameter|numeric parameter|-|`sqrt(9)` evaluates to `3`
`sin`/`cos`/`tan` |-| calculates sinus/cosinus/tangens of given parameter | numeric parameter in degree(!)| - | `sin(90)` evaluates to `1`
`abs`|-| calculates absolute value | numeric parameter | - | `abs(-34)` evaluates to `34`
`round`|-| rounds decimal values mathematically | value to round | optional: number of places to round to | `round(4.65)` evaluates to `5`, `round(4.65; 1)` evaluates to `4.7`
`if`|-| evaluates conditions and returns conditional values | list of if-then-else-values. See previous section for details | - | `if(3<4;5;6)` evaluates to `5`
`checksum`|`cs`| calculates checksum of given numeric value. Calculates lettervalue if given paramter is of type text | positive integer or text | - | `checksum(345)` evaluates to `12`
`ichecksum`|`ics`| calculates iterative checksum of given numeric value. Starts from lettervalue if given parameter is of type text | positive integer or text | - | `ichecksum(345)` evaluates to `3`
`lettervalue`|`lv`, `wordvalue`, `wv` | calculates lettervalue of given string value | string | - | `lettervalue('test')` evaluates to `64`
`rot`|-| calculates rotated string of given string value | string | count to rotate by | `rot('abc'; 1)` evaluates to `'bcd'`
`rot13`|-| calculates rotated-13 of given string value | string | - | `rot13('abc')` evaluates to `'nop'`
`roman`|-| scans a given string value as a roman number and returns its decimal value | string | - | `roman('VI')` evaluates to `6`.|-|
`vanity`|`vanitycode`, `vc`| returns the vanity code of a string | string | - | `vanity('cgeo')` evaluates to `2436`.

# Variables

Variables are used in a formula as placeholders for values. When a formula containing a variable is evaluated, it needs to be passed a value for each of the contained variables in order to be correctly evaluated. 

Variable names are case sensitive and have to start with an alpha. Remaining chars can be alpha or digits. Examples for legal variable names are: `Test`, `T1`, `t`, `Tt123`. Examples for non-legal variable names are: `1a`, `2`

One-letter-variables can just be typed into the formula and will be evaluated along. For example, the formula `A + 2` is valid. If `A` has the value `5`, the formula will evaluate to `7`.

If multiple chars are concatenated within a formula, they will be interpreted as individual one-letter-variables. For example, the formula `AA + 2` will be interpreted as variable `A` concatenated two times and adding `2` afterwards. If `A=4`, this formula will evaluate to `44 + 2 = 46`. See following section for more details wrt concatenation.

Variable names longer than one char can be declared in Unix-Bash-Style by prepending their name with `$`. For example, a variable named `Test` is can be referenced using `$Test`. The formulua `$Test + 2` is valid. If value for variable `Test` is `4` the formula will evaluate to `6`. 

In situations where variable name conflicts with following alphas/chars, the variable name can be enclosed in `{}` to differentiate it from following text. For example, the following expression will concatenate the value of variable `Test` with the value of variable `A`: `${Test}A`
 
Some more complex examples:
* The formula `A + $A * $Test - t` uses three variables named `A`, `Test` and `t`. The variable `A` is used in two places. Assuming `A=2`, `Test=3` and `t=1`, the formula would evaluate to `7`.
* The formula `AA + b + $A1` uses three variables `A`, `b` and `A1`. Assuming `A=2`, `b=3` and `A1=4`, the formula would evaluate to `29` ( = 22 + 3 + 4)
* The formula `AB(B+1)` uses two variables `A` and `B`. Assuming `A=2` and `B=3`, the formula would evaluate to `234` 
* The formula `$AB(B)(B+1)` uses two variables `AB` and `B`. Assuming `AB=2` and `B=5`, the formula would evaluate to `256` 
* Using `{}` syntax, the previous example could also be written like this: ${AB}B(B+1)

# Concatenations

If multiple expressions are concatenated directly after another with no separating operator, values are concatenated to a consecutive expression. This expression evaluates to a number if it forms a valid numeric expression, otherwise it evaluates to a text value.

Concatenatable expressions include e.g. integer digits, variables, expressions in parenthesis and the Overflow character (see next subsection).

For example, the formula `AA(A+4)55$Test(3)` contains two variables `A` and `Test`. Assuming `A=9` and `Test=70`, it would evaluate to `991355703`.

# Overflow character `_`

In concatenated expressions, the character `_` can be used as an overflow sign. It is a placeholder for possible spillovers if numeric variables evaluate to a value with more than one digit, otherwise it is filled with 0. An example should make the usage clear:

* The Formula `1A` with `A=2` will evaluate to `12`
* The Formula `1_A` with `A=2` will evaluate to `102`
* The Formula `1_A` with `A=23` will evaluate to `123`
* The Formula `1__A` with `A=23` will evaluate to `1023`
* The Formula `1__A` with `A=234` will evaluate to `1234`

# Range Expressions

You can specify ranges in formulas using `[]`. This is needed when variables are used in a context where a range of values should be iterated over. A prominent example is the "Generate Waypoints" function.

An example for a range expression is `[0-9]`. This specifies a range with 10 values (the integer values 0 to 9).

You may specify consecutive values using `,` as a delimiter. You may exclude values or value ranges by prepending a `^` to it. Ranges are parsed from left-to-right, giving an order to the elements in the range. For example the following are valid range specifications:
* `[0-2, 4]` evaluates to a range containing `0`, `1`, `2` and `4`.
* `[0-3, ^1-2]` evaluates to a range containing `0` and `3`.
* `[0-3, ^1-2, 5]` evaluates to a range containing `0`, `3` and `5`.

When a range is used in a context where only one value is allowed (this is the case in normal calculation), the first range value is used for calculation. For example, the expression `[8, 0-9]` will evalulate to `0` in a normal calculation context, while `[8, 0-9]` will evalulate to `8`.

Ranges currently support only positive constant integer values. A range must always be evaluate to at least 1 value and a range may not evaluate to more than 20 values. For example the following ranges are invalid:
* `[]`: empty
* `[5, ^0-9]`: evaluates to empty
* `[0-1000]`: evaluates to more than 20 entries
* `[-5]`: negative int not allowed
* `[A]`: variables not allowed

A formula may include one or more range definitions mixed with normal other formula parts. For example the following formulas are valid:
* `3*[0-2]`: evaluates to values `0`, `3` and `6`
* `A*[4, 7]`: for `A=3` this evaluates to values `12` and `21`
* `[1-2]*[3-4]`: evaluates to `3`, `6`, `4` and `8`.

# Comments

You may enter comments into formula expressions using the `#` character. Comments end at next `#` or at end of expressions. Everything in a comment is ignored during evaluation. For example:
* `A * 5 # test comment` for `A=3` evaluates to `15`
* `3.14 # this is pi # * 2 # and this is two` evaluates to `6.28`
