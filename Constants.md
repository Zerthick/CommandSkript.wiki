Command Skript supports Constant Assignments

Constant assignments are in the form `<id> = <value>;`, for example `A = 3 + 4;`. The constant `A` can now be used later in your script.  Constants do not need to be declared ahead of time before they can be assigned, however attempting to utilize an unassigned constant will produce an error. Constant identifiers **must** begin with a uppercase letter and can include upper and lowercase letters, the underscore character, and numbers. Ex: `MyConst` is a valid constant identifier, but `myVar`, `var$`, or `9a` are not. Unlike variables, once a constant has been assigned it **cannot** be reassigned.

Ex:
```
a = 3 + 4;         \\ a=7
B = a - 4;         \\ B=3
a = 4;             \\ OK
B = a;             \\ ERROR - cannot reassign constant!
```