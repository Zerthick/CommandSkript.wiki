Command skript supports the following basic control structures:

# If 
Command skript allows you to control the execution of statements based on conditional expressions. The most basic way to do this is through the if statement. An if statement is in the following form:

```
if <expression> do
    <true code>
end
```

Here `expression` returns some **Boolean** value. If it evaluates to `true` then `true code` will be executed. For example consider the following snippet of code:

```
a = 4;

if a < 5 do
    a = 7;
end 
```

Here the expression `a < 5` evaluates to `true` and so `a` gets assigned a value of 7.

# If-Else
Command skript also supports conditional branching in the from of an if-else statement. An if-else statement is in the following form:

```
if <expression> do
    <true code>
else do
    <false code>
end
```

Here `expression` returns some **Boolean** value. If it evaluates to `true` then `true code` will be executed otherwise `false code` will be executed. For example consider the following snippet of code:

```
a = 5;

if a < 5 do
    a = 7;
else do
    a = 6;
end 
```

Here the expression `a < 5` evaluates to `false` and so `a` gets assigned a value of 6.

# If-Else-IF
Finally, you can chain these statements together into an if-else-if ladder in the form of:

```
if <expression1> do
    <true1 code>
else if <expression2> do
    <true2 code>
else do
    <false code>
end
```
For example

```
a = 5;

if a < 5 do
    a = 7;
else if a >= 5 && a <= 7 do
    a = 6;
else do 
    a = 5;
end
```

Here the expression `a >= 5 && a <= 7` evaluates to `true` and so `a` gets assigned a value of 6.