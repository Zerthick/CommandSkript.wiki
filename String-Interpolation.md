One of the more sophisticated aspects of Command Skript is String Interpolation, this allows you to embed the value of variables directly within strings, this is done by encapsulating the variable name within `${}` in the string. For example, consider the following code snippet.

```
name = 'Bob';
greeting = 'Hello ${name}';
``` 

`greeting` will now have a value of `'Hello Bob'`. This works for variables, constants, and special variables.