![image](https://user-images.githubusercontent.com/113137184/230156783-05b71168-e073-477d-859c-fcd3fce8d194.png)

# Syntax and Semantics
## [Variables](https://www.mathworks.com/help/matlab/matlab_env/create-and-edit-variables.html)
To create a variable, simply choose a name for the variable and assign a value to it using the = operator. For example:
```
x = 5;
```
This creates a variable called x and assigns the value 5 to it.

You can perform arithmetic operations on variables, just like you can with numbers. For example:
```
y = x + 3;
```
This creates a new variable called y and assigns it the value 8.

You can also assign the result of a calculation to a variable. For example:
```
z = sin(x);
```
This creates a new variable called z and assigns it the value of the sine of x.

Matlab also supports complex numbers, and you can create a complex variable using the i or j suffix. For example:
```
c = 2 + 3i;
```
This creates a complex variable called c with a real part of 2 and an imaginary part of 3.

You can display the value of a variable in the command window using the disp function. For example:
```
disp(x);
```
This will display the value of the x variable in the command window.

Finally, you can clear a variable from the workspace using the clear function. For example:
```
clear x;
```
This will remove the x variable from the workspace.

## Arithmetic 
Here are some [basic arithmetic operations](https://www.geeksforgeeks.org/matlab-syntax/) in Matlab:

| Operator | Operation                | Sample Input | Sample Output |
|  :----:  |          :----           |    :----:    |     :----:    |
| +        | Addition                 | 20 + 30      | 50            |
| –        | Subtraction              | 20 – 30      | -10           |
| *        | Multiplication           | 20 × 30      | 600           |
| ^        | Exponentiation           | 2 ^ 3        | 8             |
| \        | Left-division operator.  | 10\5         | 0.5000        |
| /        | Right-division operator. | 10/5         | 2             |
| mod(a,b) | Modulus                  | mod(5,2)     | 1             |

## Comparisons
Here are some basic [relational operations](mathworks.com/help/matlab/relational-operators.html) in Matlab:
| Operator | Operation  |
|  :----:  | :----      |
| ==       | Determine equality |
| >=       | Determine greater than or equal to |
| >        | Determine greater than |
| <=       | Determine less than or equal to |
| <        | Determine less than |
| ~=       | Determine inequality |
| isequal  | Determine array equality |
| isequaln | Determine array equality, treating NaN values as equal |

## Logical Operators in Matlab
Here are some [logical operators](https://www.mathworks.com/help/matlab/logical-operations.html) in Matlab
| Operator | Operation  |
|  :----:  | :----      |
| & | Find logical AND |
| Short-Circuit && | Logical AND with short-circuiting |
| ~ | Find logical NOT |
| \| | Find logical OR |
| Short-Circuit \|\| | Logical OR with short-circuiting |
| xor | Find logical exclusive-OR |
| all | Determine if all array elements are nonzero or true |
| any | Determine if any array elements are nonzero |
| false | Logical 0 (false) |
| find | Find indices and values of nonzero elements |
| islogical | Determine if input is logical array |
| logical | Convert numeric values to logicals |
| true | Logical 1 (true) |

## [Conditional Statements](https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html) and [Loops](https://www.mathworks.com/help/matlab/matlab_prog/loop-control-statements.html)

### if 
The simplest type of conditional statement is the if statement. The basic syntax is as follows:
```
if condition1
    % Code to execute if condition1 is true
elseif condition2
    % Code to execute if condition2 is true
else
    % Code to execute if all conditions are false
end

if condition1
    % Code to execute if condition1 is true
elseif condition2
    % Code to execute if condition2 is true
else
    % Code to execute if all conditions are false
end
```

### switch
Here is the general syntax for [switch](https://www.mathworks.com/help/matlab/ref/switch.html) statements in matlab: 
```
switch switch_expression
   case case_expression
      statements
   case case_expression
      statements
    ...
   otherwise
      statements
end
```

### for loop
General syntax:
```
for i = start_value:step:end_value
    % Code to execute inside the loop
end

sum = 0;
for i = 1:10
    sum = sum + i;
end
```

### while loop
General syntax:
```
while condition
    % Code to execute inside the loop
end

sum = 0;
i = 1;
while sum < 100
    sum = sum + i;
    i = i + 1;
end
```

General summary of loops and conditionals [here](https://www.mathworks.com/help/matlab/control-flow.html).

## Functions

In Matlab there are [several types of functions ](https://www.mathworks.com/help/matlab/function-basics.html)including:
* Anonymous Functions
* Nested Functions
* Local Functions
* Private Functions

You [define a function](https://www.geeksforgeeks.org/how-to-create-a-function-in-matlab/?ref=rp) using the following syntax:
```
function output = myFunction(input)
    % Function body goes here
end
```
You can have multiple input and output arguments if needed.

Inside the function body, write the code that you want the function to execute. For example:
```
function output = myFunction(input)
    output = input * 2;
end
```
This function takes a single input argument, input, and returns the result of multiplying it by 2.

To call the function, simply type its name and pass in the required input arguments. For example:
```
result = myFunction(5);
```
This will call the myFunction function with an input of 5, and store the result in the variable result.

# Data Structures and Libraries

# Supported Paradigms

# Under-the-hood

# Final Reflection