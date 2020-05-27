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
### Re-assigment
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

Each of the values you assign to a variable represents a particular value - for example, "John" is a sequence of characters, 13 is a whole number, 3.14 is a decimal number, Is it Raining (true) is a boolean condition.

The type of value a variable holds defines the datatype. The simple types are:

|Datatype|Repesented by|Notes|Examples
|-----|------|-------|----------|
|String|str|A sequence of characters| "John", "Simon", "13", "True"
|Integer|int|Whole numbers|12, -333,19292
|Float|float|Decimal numbers|1.2, 3.434, 3.455555
|Boolean|bool|True or fals| is_it_sunny=True, is_tall=False

Examples of datatypes:
```
## str datatype
first_name = "John"

# int <- integer type
age = 12

# bool <- boolean - True or False
is_it_sunny = True

# float -> a decimal number type
flour_for_cake_kilograms = 1.3
```
### Type builtin function

To find out the type of a variable, use "type" function.

```
# use builtin function "type" to find out the datatype
print(type(age)) ## int type
print(type(is_it_sunny)) # bool type
print(type(first_name)) # str type
print(type(flour_for_cake_kilograms)) # float type
```
We can also hold the type of a variable in another variable:

```
#my_flour_for_cake_type hold the type (not the value)
my_flour_for_cake_type = type(flour_for_cake_kilograms)
print(my_flour_for_cake_type)
```

### Exercises
Try these simple exercises

- Nando's sauce is very spicy, indeed. Represent this as a boolean variable and print the type!
is_sauce_spicy = <here>
print("..")

- Create a variable named hobby with your hobby and print it. Print out the type
- Create a variable named age and print out the type of the variable
- Create a variable with your hobby and print out the type of the variable
- Create a variable with your friend's grade and print out the type of the variable

Python is a dynamically typed language. That means we can re-assign the values to the same variable, we can also change the _type_ of the variable too. But be careful, the types may be re-changed. Let's look at an example:

```
my_name = "Simon"
print(type(name)) # This will print str type

# However this will change the type of the variable:
my_name = True
print(type(my_name)) # Prints boolean! 
```
## Variable Naming Conventions
- All variables can be named with letters, numbers, and underscore. 
-- my_name, age, mommas_golden_recipe
- No variables can start with a number
-- 1man_band is incorrect. one_man_band is correct. Or man_bad_1 (I know, it's stupid name :))
- Use lowercased words. You can join more than one word with an underscore
- The preferred way is to use a snake case (using underscore between two words). Camelcase is not preferred
-- Eg: my_name, weight_of_planet_earth etc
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


