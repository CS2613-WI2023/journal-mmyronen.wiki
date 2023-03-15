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

Returns true if all the expression true, or returns false if at least one part of the expression is false. 
```
(and) ; returns #t, because there are no expressions that evaluate to false
(and #t #t #t) ; returns #t, because all the expressions evaluate to true
(and #t #f #t) ; returns #f, because one of the expressions evaluates to false
(and (> 2 1) (< 3 5) (= 4 4)) ; returns #t, because all the expressions evaluate to true
```
It should be noted that and returns the value of the last expression that is evaluated if all expressions are true. For example:
```
(and #t 5 "hello") ; returns "hello", because the last expression is the one that evaluates to a truthy value
```

### or
The [general syntax](https://docs.racket-lang.org/reference/if.html) for `or` is `(or expr ...)`

'or' takes one or more expressions as arguments and returns the first expression that evaluates to a truthy value, or #f if none of the expressions evaluate to a truthy value.

Here are some examples:
```
(or #f #f #f) ; returns #f, because all expressions evaluate to false
(or #f #f #t) ; returns #t, because the third expression evaluates to true
(or (> 2 1) (< 3 5) (= 4 5)) ; returns #t, because the first expression evaluates to true
(or #f 5 "hello") ; returns 5, because it is the first expression that evaluates to a truthy value
```

### not
`not` negates true or false. For example:
```
(not (even? 43))              => #t
(not (even? 42))              => #f
```
### if
The [general syntax](https://docs.racket-lang.org/reference/if.html) for `if` is `(if test-exp then-expr else-expr)`.

The if form evaluates the test expression, and if it evaluates to a truthy value, it evaluates and returns the then expression. If the test expression evaluates to a falsey value, it evaluates and returns the else expression (if provided), or returns #f if the else expression is omitted.
```
(if (= 2 2) "yes" "no") ; returns "yes", because the test expression (= 2 2) is true
(if (> 2 3) "yes" "no") ; returns "no", because the test expression (> 2 3) is false
(if (= 2 2) "yes") ; returns "yes", because there is no else expression provided
(if (> 2 3) "yes") ; returns #f, because there is no else expression provided

```

### cond
`cond` is a special form that is used to evaluate multiple expressions in order and return the result of the first one that evaluates to a non-false value. The general syntax of `cond` is as follows:

```
(cond cond-clause ...)

cond-clause = [test-expr then-body ...+]  
            | [else then-body ...+]  
            | [test-expr => proc-expr]  
            | [test-expr]
```
For example:
```
(define (check-number x)
  (cond
    [(= x 0) "The number is zero."]
    [(> x 0) "The number is positive."]
    [(< x 0) "The number is negative."]
    [else "The input is not a number."]))

(check-number 0)         ; would return The number is zero. 
(check-number 3)         ; would return The number is positive.
(check-number -3)        ; would return The number is negative.
(check-number "pizza")   ; would return The input is not a number.
```

## Functions 

### Anonymous Functions
To create anonymous functions, you can use the lambda special form. The general [syntax](https://courses.cs.washington.edu/courses/cse341/12au/racket/basics.html) is:
```
(lambda (param1 param2 ... paramk)  ; list of formals
        expr)                       ; body
```
To use an anonymous function you must first provide the parameters, then the expression, the values passed into the params should be included in brackets that envelop the function as an example:
```
((lambda (x y)
         (* (+ x y)(+ x y)))
2 3) ; <--- note the values here, this function would return 25
```

### Named Functions 
The general syntax for a named function is:
```
(define (function-name param1 param2 ... paramk)
        expr)
```
Similarly to anonymous functions, named take parameters, and an expression. They also require a name, and can be called from anywhere in the program. For [example](https://courses.cs.washington.edu/courses/cse341/12au/racket/basics.html):
```
(define (add-one x)
        (+ 1 x))
(add-one 3)    ; would return 4
```

## Loops
### [for loop]((https://beautifulracket.com/explainer/loops.html))
In racket, for loops must have an iterator binding (can have more than one) and a body of expressions(s). These are some [examples](https://beautifulracket.com/explainer/loops.html) of a for loop:
```
(for ([i (list 1 2 3)]) ; iterator binding   
   (println i))         ; expression

; would print out 
; 1
; 2
; 3

(for ([i (list 1 2 3)]       
      [j (list 1 2)])   ; note the two iterator bindings
   (println (list i j)))

; would print out 
; '(1 1)
; '(2 2)
```

### [while loop](https://docs.racket-lang.org/dyoo-while-loop/index.html)
The general syntax for a while loop in racket is `(while test body ...)`. Repetition will happen as as long as the evaluation of the body results in the test being true. You can break out of the innermost loop using `(break)` and restart the inner most loop using `(continue)`. Here is an example:
```
; repeatedly prints the value of a variable i while it is less than 5
(define i 0)
(while (< i 5)
  (displayln i)
  (set! i (+ i 1)))
```
# Data Structures and Libraries
## List

## Map

# Supported Paradigms

# Under the Hood

# Final Thoughts
