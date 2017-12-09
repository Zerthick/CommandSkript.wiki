Command Skript also comes with several built-in functions to facilitate easier command automation.  Current supported functions are:

|Function                                                                          | Description                                                                                 |                        
|----------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
|[print](https://github.com/Zerthick/CommandSkript/wiki/Funtions#print)(expression)| Prints the value of an expression to the console via the executing plugin's provided logger |

# Print
`print(expression)`

Prints the value of an expression to the console via the executing plugin's provided logger
### Parameters:
`expression` - The expression to print

***

# Size
`size(string)`

Returns the number of characters in a given string
### Parameters:
`string` - The string to count the number of characters in
### Returns:
The number of characters in the provided string

***

# Size
`size(list)`

Returns the number of elements in a given list
### Parameters:
`list` - The list to count the number of elements in
### Returns:
The number of elements in the provided list

***

# Rand
`rand(lower, upper)`

Returns a random decimal value between two numbers
### Parameters:
`lower` - The lower inclusive bound with which to generate a number

`upper` - The upper inclusive bound with which to generate a number

### Returns:
A random decimal value between the lower and upper bound inclusive

***

# Round
`round(number)`

Rounds a decimal value to the nearest whole number
### Parameters:
`number` - The number to round
### Returns:
The provided number rounded to the nearest whole number

***

# Floor
`floor(number)`

Rounds a decimal value down to the nearest whole number
### Parameters:
`number` - The number to round down
### Returns:
The provided number rounded down to the nearest whole number

***

# Ceil
`ceil(number)`

Rounds a decimal value up to the nearest whole number
### Parameters:
`number` - The number to round up
### Returns:
The provided number rounded up to the nearest whole number

***

# Check
`check(string)`

Checks if the executor of the skript has a permssion
### Parameters:
`string` - The permission to check
### Returns:
A boolean value representing if the skript executor has the provided permission

***

# Player
`player()`

Checks if the executor of the skript is a player
### Returns:
A boolean value representing if the skript executor is a player

***

# Ex
`ex(string...)`

Executes the provided series of commands with the skript executor as the source
### Parameters:
`string` - The series of commands to execute

***

# Qx
`qx(string...)`

Executes the provided series of commands with the console as the source
### Parameters:
`string` - The series of commands to execute