CommandSkript also supports lists of values. They are declared in the form `<variable> = [<val1>, <val2>, ...];`. For example `myList = [1, 2, 3, 4];`. 

The values contained within a list need not be of all the same type, for example `myMixedList = [1, true, 'hello'];`.

To assess an element of a list, the syntax is `<id>[<index>]`, where `index` is the index of the desired element. The first element has an index of 0!

Ex:
```
myList = [1, true, 'hello', 2];
a = myList[0];                   // a=true
b = myList[3];                   // b=2
c = myList[4];                   // ERROR - Index out of bounds!
``` 

