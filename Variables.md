Command Skript supports Variable Assignments

# Variables
Variable assignments are in the form `<id> = <value>`, for example `a = 3 + 4`. The variable `a` can now be used later in your script.  Variables do not need to be declared ahead of time before they can be assigned, however attempting to utilize an unassigned variable will produce an error. Variable identifiers **must** begin with a lowercase letter and can include upper and lowercase letters, the underscore character, and numbers. Ex: `myVar` is a valid variable identifier, but `MyVar`, `var$`, or `9a` are not. 

Ex:
```
a = 3 + 4         \\ a=7
b = a - 4         \\ b=3
c = 'Hello'
d = c * b         \\ d='HelloHelloHello'
d = 'Hello World' \\ d='Hello World'
```
