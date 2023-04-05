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
The main data structures in Matlab are arrays, cell arrays, and tables.

## [Arrays](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html)
Arrays are the fundamental data structure in Matlab, and they can be used to store both numerical and non-numerical data. Matlab supports several types of arrays, including vectors, matrices, and multidimensional arrays.

The general syntax to make an array is using the `[]` brackets:
```
A = [1, 2, 3, 4, 5];
```
Since Matlab is used for mathematical purposes a lot of the time, an array is interpreted as a vector and can be created using the various methods below:
```
B = 1:5; % creates a row vector [1, 2, 3, 4, 5]
C = 0:0.5:2; % creates a row vector [0, 0.5, 1, 1.5, 2]
D = 10:-2:2; % creates a row vector [10, 8, 6, 4, 2]
E = linspace(0, 1, 5); % creates a linearly spaces row vector [0, 0.25, 0.5, 0.75, 1]
F = logspace(0, 2, 3); % creates a logarithmically spaced row vector [1, 10, 100]
```

## [Cell Arrays](https://www.mathworks.com/help/matlab/ref/cell.html) 
Cell arrays are a type of array that can contain elements of different data types. They are useful for storing heterogeneous data.

Some examples:
```
A = {'hello'};
B = {'apple', 'banana', 'cherry'};
C = {1, 'hello', [2 3 4]};
D = {[], 'hello', []};
```

## [Tables](https://www.mathworks.com/help/matlab/tables.html)

Example:
```
% Define the variables
name = {'Alice'; 'Bob'; 'Charlie'; 'David'; 'Emily'};
age = [25; 32; 27; 41; 29];
height = [1.65; 1.78; 1.72; 1.85; 1.63];

% Create the table
T = table(name, age, height);
```

You can also add row names to the table by specifying them in the `'RowNames'` argument:
```
% Define the variables
name = {'Alice'; 'Bob'; 'Charlie'; 'David'; 'Emily'};
age = [25; 32; 27; 41; 29];
height = [1.65; 1.78; 1.72; 1.85; 1.63];

% Create the table with row names
T = table(age, height, 'RowNames', name);
```
You can also add variable descriptions and units using the `'VariableDescriptions'` and `'VariableUnits'` arguments:
```
% Define the variables
name = {'Alice'; 'Bob'; 'Charlie'; 'David'; 'Emily'};
age = [25; 32; 27; 41; 29];
height = [1.65; 1.78; 1.72; 1.85; 1.63];

% Create the table with descriptions and units
T = table(age, height, 'RowNames', name, ...
    'VariableDescriptions', {'Age of the person', 'Height of the person'}, ...
    'VariableUnits', {'years', 'meters'});

```

# [Supported Paradigms](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html)
Matlab supports several programming paradigms, including:
1. Imperative programming: This is the most common paradigm used in Matlab, where programs are composed of a sequence of statements that change the program state. It includes the use of loops, conditional statements, and function calls.

2. Functional programming: This paradigm emphasizes the use of functions and avoids changing the program state. In Matlab, this can be achieved through the use of anonymous functions, function handles, and higher-order functions.

3. Object-oriented programming: This paradigm emphasizes the use of objects and classes to represent and manipulate data. Matlab supports object-oriented programming through the use of classes, methods, and properties.

4. Procedural Programming: Matlab supports procedural programming, which is a programming paradigm that focuses on procedures or subroutines that are called to perform specific tasks. Matlab supports procedural programming through the use of functions and scripts. Matlab also supports other procedural programming constructs, such as loops, conditional statements, and variables. 

# Under-the-hood

## Interpretation
Instead of compilation, Matlab uses interpretation, where [An interpreter takes as input a program in some language, and performs the actions written in that language on some machine.](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html). [As soon as you type a MATLAB command on the MATLAB’s command-line and press enter, the MATLAB interpreter executes the statement. MATLAB programs can also be compiled using MATLAB Compiler, to create standalone applications to be executed later when desired.](https://www.cdslab.org/matlab/notes/preliminary-foundations/matlab-for-beginners/index.html)

## Memory Management
Matlab uses a dynamic memory allocation technique known as [garbage collection](https://www.mathworks.com/help/compiler_sdk/cxx/about-memory-management-and-cleanup.html) to manage memory usage. When a variable is no longer needed or is reassigned, Matlab automatically frees up the memory it was using. This helps to prevent memory leaks and makes memory management easier for the programmer.

## Language Interfacing
Matlab is designed to be highly interoperable with other programming languages, software, and hardware. It provides a number of tools and functions that allow it to interface with external programs, libraries, and hardware devices.

Matlab supports several popular programming languages, including C, C++, Java, Python, and .NET, through the use of external libraries and toolboxes. This allows programmers to integrate code written in other languages into Matlab programs, or to call Matlab functions from other languages.

# Final Reflection
![image](https://user-images.githubusercontent.com/113137184/230234599-7ca5e41a-3bdc-46f5-9288-72c7a0d6658d.png)

Overall, Matlab is a pretty cool language but the end of the semester student burnout is real so I would have to relearn a lot of it :) 
(a.k.a. brain no work no more)