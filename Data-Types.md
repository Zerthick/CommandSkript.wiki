Command skript has 3 basic data types

# Boolean
The **Boolean** datatype represents the result of a *Boolean Expression*, i.e. either *true* or *false*

Values of type boolean support three operations:

## AND
The AND operator, represented by `&&` returns true if both the left-hand and right-hand side are true, false otherwise:

| Expr | Result |
| ---  |  :-:   |
| `true && true`  | `true` |
| `true && false` | `false`|
| `false && true` | `false`|
| `false && false` | `false`|


## OR
The OR operator, represented by `||` returns true if either the left-hand or right-hand side are true, false otherwise:

| Expr | Result |
| ---  |  :-:   |
| `true \|\| true`  | `true` |
| `true \|\| false` | `true`|
| `false \|\| true` | `true`|
| `false \|\| false` | `false`|


## NOT
The NOT operator, represented by `!` inverts the value of a boolean, true becomes false and false becomes true:

| Expr | Result |
| ---  |  :-:   |
| `!true`  | `false` |
| `!false` | `true`|

# Number
The **Number** datatype represents a numerical value, either an integer (1, -4, 70) or a decimal (3.14, -5.2, 7.6)

Values of type number support the following operations:

## Add, Subtract, Multiply, Divide

The add operator is represented by `+`, subtract by `-`, multiply by `*`, and divide by `\`. Importantly when performing division, all numbers are treated as decimals, and so a decimal value will be returned.

| Expr | Result |
| ---  |  :-:   |
| `3 + 4`  | `7` |
| `1 - 2.5` | `-1.5`|
| `4 * -3.7` | `-14.8`|
| `3 / 4` | `0.75`|

## Power, Modulus

The power operator is represented by `^`, [modulus](https://en.wikipedia.org/wiki/Modulo_operation) is represented by `%`

| Expr | Result |
| ---  |  :-:   |
| `3 ^ 2` | `9` |
| `5 % 4` | `1` |

## Equal, Not Equal, Less Than, Greater Than, Less Than or Equal, Greater Than or Equal

The equal operator is represented by `==`, not equal by `!=`, less than by `<`, and greater than by `>`, less than or equal by `<=`, and greater than or equal by `>=`. Importantly all of these operators return a value of type boolean.

| Expr | Result |
| ---  |  :-:   |
| `3 == 2` | `false`|
| `3 != 2` | `true` |
| `4 < 5`  | `true` |
| `7 > 10` | `false`|
| `2 <= 2` | `true` |
| `5 >= 9` | `false` |

# String
The **String** datatype represents a sequence of characters, it is enclosed within single-quotes `'`, for example `'Hello'` or `'$%@@$% This is a String -=-3412'`.

Values of type string support the following operations:

## Concatenation
Two strings may be combined together via the concatenation `+` operator, if the value to be concatenated is not a string, it will be converted to such to perform the operation 

| Expr | Result |
| ---  |  :-:   |
| `'Hello' + 'World'` | `'HelloWorld'`|
| `'Hello' + 5` | `'Hello5'`|

## Multiplication
A string may be duplicated and concatenated with itself by using the multiplication `*` operator

| Expr | Result |
| ---  |  :-:   |
| `'Hello'` * 3 | `'HelloHelloHello'`|
 