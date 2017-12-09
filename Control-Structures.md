Command skript supports the following basic control structures:

# Conditional Statements
Command skript allows you to control the execution of statements based on conditional expressions.

## If 
The most basic way to do this is through the if statement. An if statement is in the following form:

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

## If-Else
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

## If-Else-IF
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
For example:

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
Ladders may include an unlimited number of intermediate else-if statements, but at most one terminating else statement.
# Loops
Command skript allows you specify repeating a block of code in the form of loops.

## While
The most basic loop is the while loop. It has a form of:

```
while <expression> do
    <code>
end
```

Here `expression` returns some **Boolean** value. If it evaluates to `true` then `code` will be executed. The loop repeats until the expression evaluates to `false`. **IMPORTANT:** Make sure the expression will eventually evaluate to false, otherwise you will be stuck in an infinite loop! For example consider the following snippet of code:

```
a = 'hello';
counter = 0;

while counter < 3 do
    a = a + 'hello';
    counter = counter + 1;
end
```
Here the loop will execute 3 times and so `a` will have a final value of `'hellohellohello'`, this is equivalent to doing `a * 3`.

## For
Command Skript also includes a for loop in the form of:

```
for <var> = <init> to <final> do
    <code>
end
```

Here `var` is a new variable which will be given an initial integer value of `init`, the loop will then repeat, incrementing `var` by 1 until it reaches a value of `final`, at which point it will perform it's final iteration and then terminate. While the loop executes, `var` will be accessible within the loop. For example consider the following snippet of code:

```
sum = 0;

for a = 1 to 3 do
    sum = sum + a;
end
```

Here the loop will execute 3 times and `sum` will have a final value of 1 + 2 + 3 or 6.

# Scope
When entering do-end blocks of code, Command Skript utilizes static scoping. What this means is that variables declared outside the block are visible within the block, but variables declared within the block are not visible outside the block.  For example, consider the following snippet of code: 

```
a = 4;

if a < 5 do
    a = 7; // We can access a even though it was declared outside of this block
    b = 4;
end

c = a + b; // Error! b is not visible outside of its block 
```

Here we can access the outside variable `a` from within the block, but we cannot access `b` from outside the block.