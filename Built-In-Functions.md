CommandSkript also comes with several built-in functions to facilitate easier command automation.  Current supported functions are:

|Function                                                                           | Description                                                                                 |                        
|-----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
|[print](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#print)(expression) | Prints the value of an expression to the console via the executing plugin's provided logger |
|[size](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#size)(string)       | Returns the number of characters in a given string                                          |
|[size](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#size-1)(list)       | Returns the number of elements in a given list                                              |
|[rand](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#rand)(lower, upper) | Returns a random decimal value between two numbers                                          |
|[round](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#round)(number)     | Rounds a decimal value to the nearest whole number                                          |
|[floor](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#floor)(number)     | Rounds a decimal value down to the nearest whole number                                     |
|[ceil](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#ceil)(number)       | Rounds a decimal value up to the nearest whole number                                       |
|[check](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#check)(string)     | Checks if the executor of the skript has a permission                                       |
|[player](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#player)()         | Checks if the executor of the skript is a player                                            |
|[ex](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#ex)(string...)        | Executes the provided series of commands with the skript executor as the source             |
|[qx](https://github.com/Zerthick/CommandSkript/wiki/Built-In-Functions#qx)(string...)        | Executes the provided series of commands with the console as the source                     |

# print
`print(expression)`

Prints the value of an expression to the console via the executing plugin's provided logger
### Parameters:
`expression` - The expression to print

***

# size
`size(string)`

Returns the number of characters in a given string
### Parameters:
`string` - The string to count the number of characters in
### Returns:
The number of characters in the provided string

***

# size
`size(list)`

Returns the number of elements in a given list
### Parameters:
`list` - The list to count the number of elements in
### Returns:
The number of elements in the provided list

***

# rand
`rand(lower, upper)`

Returns a random decimal value between two numbers
### Parameters:
`lower` - The lower inclusive bound with which to generate a number

`upper` - The upper inclusive bound with which to generate a number

### Returns:
A random decimal value between the lower and upper bound inclusive

***

# round
`round(number)`

Rounds a decimal value to the nearest whole number
### Parameters:
`number` - The number to round
### Returns:
The provided number rounded to the nearest whole number

***

# floor
`floor(number)`

Rounds a decimal value down to the nearest whole number
### Parameters:
`number` - The number to round down
### Returns:
The provided number rounded down to the nearest whole number

***

# ceil
`ceil(number)`

Rounds a decimal value up to the nearest whole number
### Parameters:
`number` - The number to round up
### Returns:
The provided number rounded up to the nearest whole number

***

# check
`check(string)`

Checks if the executor of the skript has a permission
### Parameters:
`string` - The permission to check
### Returns:
A boolean value representing if the skript executor has the provided permission

***

# player
`player()`

Checks if the executor of the skript is a player
### Returns:
A boolean value representing if the skript executor is a player

***

# ex
`ex(string...)`

Executes the provided series of commands with the skript executor as the source
### Parameters:
`string` - The series of commands to execute

***

# qx
`qx(string...)`

Executes the provided series of commands with the console as the source
### Parameters:
`string` - The series of commands to execute