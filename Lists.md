CommandSkript also supports lists of values. They are declared in the form `<variable> = [<val1>, <val2>, ...];`. For example `myList = [1, 2, 3, 4];`. 

The values contained within a list need not be of all the same type and may be duplicates, for example `myMixedList = [1, true, 'hello', 1];`.

To access an element of a list, the syntax is `<id>[<index>]`, where `index` is the index of the desired element. The first element has an index of 0!

Ex:
```
myList = [1, true, 'hello', 2];
a = myList[0];                   // a=true
b = myList[3];                   // b=2
c = myList[4];                   // ERROR - Index out of bounds!
``` 

In addition, lists support the following operations:  
Assume for all examples we had declared `myList` as follows `myList = ['a','b','c','d']`

## Addition
Additional elements can be added to a list using the add `+` operator

| Expr | Result |
| ---  |  :-:   |
| `myList + 'e'`  | `['a','b','c','d','e']` |

## Subtraction
Elements can be removed from a list using the subtract `-` operator

| Expr | Result |
| ---  |  :-:   |
| `myList - 'b'`  | `['a','c','d']` |

## Containment
To determine whether a list contains an element the `in` operator may be used

| Expr | Result |
| ---  |  :-:   |
| `'b' in myList`  | `true` | 
| `'e' in myList`  | `false` | 