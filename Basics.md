## Hello, World!
Let's run our first program: Hello World!

```
# print is a builtin function!!
print("Hello, Howdy!")
print("Happy Birthday!")
print("Today is a nice day!")
```
Note: 
- The print is a built-in function
- Anything after the hash is considered as a comment - interpreter will ignore the comments
- Executing control is always from top to bottom

## Variables
Variables are the names given to the values. Just the way we were given names to us, we give names to values like "John" etc.

There are three parts to naming a variable:
name, assignment (=) and value:
```
## The variable name is my_name, value is "Simon" 
my_name = "Simon"
print(my_name)
```
### Reassigment
The variables can be re-assigned, as the example below shows:
```
# Original value
my_name = "Simon"
print(my_name) # prints Simon

#re-assignment
my_name = "John"
print(my_name) # This will print John instead of Simon. The variable has been re-assigned with a new value
```
### Types

Each of the value you assign to a variable represents a particular value - for example, "John" is a sequence of characters, 13 is a whole number, 3.14 is a decimal number, Is it Raining (true) is a boolean condition.

Python is a dynamically typed language. That means we can re-assign the values to the same variable, we can also change the _type_ of the variable too. But be careful, the types may be re-changed. Let's look at the example:

```
my_name = "Simon"
print(type(name)) # This will 

```
## Dynamically "typed" language!
## Static typed language

#naming convention
number_of_apples = 12
first_name = "John"
last_name = "William"

# letter or underscore
_my_occupation = "Pilot"

# this doesn't work!
# 1first_name = 1

first_name_isNotKnownYouMoron = "Ellisa"# camel-casing -> this is not for us -> classes

first_name = "Ellisa"
first_Name = "John"

FIRST_NAME = ""

# Case sensitive
print(first_name)
print(first_Name)

# MORE DESCRIPTIVE!!!!
# Underscore!
# lower cases!


