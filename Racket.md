# Syntax and Semantics
## [Variables](https://courses.cs.washington.edu/courses/cse341/12au/racket/basics.html)
The syntax for declaring **global** variables in racket is `define symbol expression`. For example:
```
(define x 17)
```
This would set the variable x to 17 in racket. Using `define` binds `symbol` (the variable name to the value `expression`.

You can also declare **local** variables using `let` or `let*`. The [general syntax](https://courses.cs.washington.edu/courses/cse341/12au/racket/basics.html) for `let` is:
```
(let ((name1 value1)
      (name2 value2)
	  ...
      (nameN valueN))
   expression1
   expression2
   ...
   expressionQ)
```
For [example](https://docs.racket-lang.org/reference/let.html):
```
(let ([x 5]) x)
> 5
```
An issue with `let` is that sometimes while the bindings are being creates, expressions cannot refer to bindings that have been made previously. For [example](https://courses.cs.washington.edu/courses/cse341/12au/racket/basics.html), this would cause an issue:
```
(let ((x 3) (y (+ x 1))) (+ x y))
```
To fix this you can use `let*`. [This](https://courses.cs.washington.edu/courses/cse341/12au/racket/basics.html) is the rewritten example that would not cause an issue using `let*`:
```
(let* ((x 3)          
       (y (+ x 1)))
    (+ x y))
```

## [Comparisons](https://courses.cs.washington.edu/courses/cse341/12au/racket/basics.html) 

### eq? 
`eq?` is a pointer comparison. It returns `#t` is the arguments provided refer to the same objects in memory. Two variables that refer to the same object are equal, and two symbols that look alike are equal. 

### eqv? 
`eqv?` is similar to `eq?` however it returns `#t` if its arguments are equal or if its arguments are numbers that have the same value. However, it should be noted that type comparisons also take place with `eqv?`. So, 1.0 and 1 would not return #t as you are comparing a float to an integer. 

### equal?
`equal?` returns true if its arguments have the same structure. [Formally](https://courses.cs.washington.edu/courses/cse341/12au/racket/basics.html), we can define `equal?` recursively. `equal?` returns `#t` if its arguments are eqv, or if its arguments are lists whose corresponding elements are equal. 

### =
`=` is used to compare two numbers. However, unlike `eqv?`, there is no type comparison. 

Two objects that are eq are both eqv and equal. Yet, two objects that are eqv are equal, but not necessarily eq and two objects that are equal are not necessarily eqv or eq.

Some [examples](https://courses.cs.washington.edu/courses/cse341/12au/racket/basics.html):
```
(define clam '(1 2 3))
(define octopus clam)              ; clam and octopus refer to the same list

(eq? 'clam 'clam)             => #t
(eq? clam clam)               => #t  
(eq? clam octopus)            => #t
(eq? clam '(1 2 3))           => #f ; 
(eq? '(1 2 3) '(1 2 3))       => #f 
(eq? 10 10)                   => #t ; (generally, but implementation-dependent)
(eq? (/ 1.0 3.0) (/ 1.0 3.0)) => #f ; (generally, but implementation-dependent)
(eqv? 10 10)                  => #t ; always
(eqv? 10.0 10.0)              => #t ; always
(eqv? 10.0 10)                => #f ; no conversion between types
(equal? clam '(1 2 3))        => #t
(equal? '(1 2 3) '(1 2 3))    => #t
(= 1 1.0)                     => #t
```

## Logical Operators & Conditionals

### and 
The [general syntax](https://docs.racket-lang.org/reference/if.html) for and is `(and expr ...)`

### or

### not
`not` negates true or false. For example:
```
(not (even? 43))              => #t
(not (even? 42))              => #f
```
### if

### cond


## Functions 

## Loops

## Recursion

# Data Structures and Libraries
## List

## Map

# Supported Paradigms

# Under the Hood

# Final Thoughts



> ([not](http://docs.racket-lang.org/reference/booleans.html#%28def._%28%28quote._~23~25kernel%29._not%29%29) ([even?](http://docs.racket-lang.org/reference/number-types.html#%28def._%28%28quote._~23~25kernel%29._even~3f%29%29) 43))
#t