# Data Types
Command skript has 3 basic data types

## Boolean
The **Boolean** datatype represents the result of a *Boolean Expression*, i.e. either *true* or *false*

Values of type boolean support three operations:

### AND
The AND operator, represented by `&&` returns true if both the left-hand and right-hand side are true, false otherwise:

| Expr | Result |
| ---  |  :-:   |
| `true && true`  | `true` |
| `true && false` | `false`|
| `false && true` | `false`|
| `false && false` | `false`|


### OR
The OR operator, represented by `||` returns true if either the left-hand or right-hand side are true, false otherwise:

| Expr | Result |
| ---  |  :-:   |
| `true \|\| true`  | `true` |
| `true \|\| false` | `true`|
| `false \|\| true` | `true`|
| `false \|\| false` | `false`|


### NOT
The NOT operator, represented by `!` inverts the value of a boolean, true becomes false and false becomes true:

| Expr | Result |
| ---  |  :-:   |
| `!true`  | `false` |
| `!false` | `true`|