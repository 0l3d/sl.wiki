# Name 
SL = Simple Language/Scripting Language/Simple scripting Language.
Whatever you call.
# Variable's
SL uses dynamic variables.
For example:
```
# Correct way to define variable
var number = 10 # integer 
var string = "Hello, World" # string 
var char = 'A' # char 
var double = 10.1 # floating point
var bool = true # booleans
var long = 0xBFFF # or binary or octal whatever
var number2 = 10 var number3 = 20 # number2 is 10 and number3 is 20

# Wrong way 
var number: int = 10 
int number = 20 
var number int = 20 
var number = 10, number2 = 40
```

# Assignments
I dont support hidden assignments in SL, code should be clear enough on its own, and you should explicitly state what you re doing, which is why assignments aren t included in expressions.
For example:
```
# Correct way
var number = 10 
$number = 23

# Correct way 
var number2 = 20 
$number2 = 10 $number = 50 # now number2 is 10 and number is 50

# Wrong way 
10 + ($number = 32) - 20 

# Wrong way 
if ($number = 32) equ 32 then # ...

# Wrong Way 
function($number = 32, "Hello", false)
```

# Conditions 
In SL the only supported condition is the if block, instead of using else or else if, you write a condition for each invalid case, which makes the code easier to understand.
For example:
```
# Condition expressions:
# equ = equal 
# eqg = equal or greater 
# eql = equal or lesser 
# > = greater 
# < = lesser 

# Correct way to use if
if (10 + 10) equ (20 + 10) - 10 then 
<CODE>
end

if $number1 equ 20 then # ...
if function(10, 10) equ 20 then # ...
if 20 > function(10, 10) then # ...

# Wrong way 
if (10 + 10) equ (20 + 10) - 10 then 
<CODE>
else if 
<CODE>
else 
<CODE>
end
```

# Loops 
SL only supports 'while' loop. Same usage with if.  
For Example:
```
var i = 0
while $i < 10 then 
   "Hello!"
   $i = $i + 1
end

# Wrong way 
while $i < 10 { #...
```
## TIP
Don`t forget that while loops are very costly in SL, so performance will decrease with heavy use of while loops as long as you make an effort to optimize their usage as much as possible, SL will continue to run at lightning speed. (SL doesn't use bytecode, so while loops can be used at a minimal level more than or at the same level as in languages like Ruby or Python.)

# Functions
SL uses a simple function syntax.
For example:
```
# Function without arguments
def func then 
<CODE>
end 

func()

# Function with arguments
def func -> number1, number2, string then 
    return $number1 + $number2 
end

# Function usage 
function(10 + 10, 10 / 2)
function($number1 + 100 / (40 + 24), 10, "Hello, World") 

# Wrong way 
def func() then #...
def func(number1, number2) then #...
def func -> number1 = 10, number2 = 20 then # ...
```

# Expressions
SL supports all mathematical expressions and solves them at the speed of light.

# Multiple File
```
import file_name # without STRING LITERAL!!
```

# Extras

Coming soon...