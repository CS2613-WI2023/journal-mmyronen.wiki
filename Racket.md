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
Racket has  many different data structures and libraries as listed below:
![image](https://user-images.githubusercontent.com/113137184/225374149-4cfab2c0-89d1-4d4c-a6fa-4b44e056a22f.png)

Unfortunately, due to the nature of our assignments I only familiarized myself with pairs and lists.

## [Pairs](https://docs.racket-lang.org/reference/pairs.html)
A pair in racket combines exactly two elements. They can be declared using the `cons` keyword. The first element can be accessed using `car` and the second element can be accessed using `cdr`. 
```
(define x (cons 1 2))

(car x)   ; 1
(cdr x)   ; 2

```
Some other methods a pair might use are: 
```
; pair? -> checks if something is a pair
(pair? (cons 1 2))   ; #t
(pair? '())          ; #f
(pair? 1)            ; #f

; null? -> checks if the pair is empty 
(null? (cons 1 2))   ; #f
(null? '())          ; #t
(null? 1)            ; #f
```

## List
To declare a list in racket, you must use the `list` key word or using `'`. Some [examples](https://beautifulracket.com/explainer/lists.html) include: 
```
(list 1 2 3)    ; prints '(1 2 3)
(list)          ; prints '()
(list a b c)    ; error: `a` is not defined
'(1 2 3)        ; (list '1 '2 '3)
'()             ; (list)
'(a b c)        ; (list 'a 'b 'c)
```
Some useful [methods](https://beautifulracket.com/explainer/lists.html) for lists in racket include:
```
; list? -> tests if something is a list
(list? '()) ; #t
(list? '(1 2 3)) ; #t
(list? 123) ; #f

; empty? (equivalent to null?) -> tests if some­thing is an empty list
(empty? '()) ; #t
(empty? '(1 2 3)) ; #f
(empty? 123) ; #f

; length -> gets the number of elements in a list
(length '()) ; 0
(length '(1 2 3)) ; 3

; apply -> append a list of values to the argu­ment list for a func­tion
(+ 1 2 3 4 5 6 7 8 9) ; 45
(apply + '(1 2 3 4 5 6 7 8 9)) ; 45
(apply + 1 2 3 4 5 '(6 7 8 9)) ; 45

; map -> applies a func­tion to every value in a list, and get back a list of return values
(map abs (list -1 2 -3 4)) ; '(1 2 3 4)
(map + '(1 2 3 4) '(10 20 30 40)) ; '(11 22 33 44)

; cons -> insert a value at the front of a list.
(cons 1 '(2 3 4)) ; '(1 2 3 4)

; append -> join multiple lists into a single list
(append '(1 2 3) '(4 5 6) '(7 8 9)) ; '(1 2 3 4 5 6 7 8 9)

; car or first -> get the first value of a list 
(car '(1 2 3 4)) ; 1
(first '(1 2 3 4)) ; 1

; cdr or rest -> get the tail of a list after the first value, which is always a list (though possibly empty).
(cdr '(1 2 3 4)) ; '(2 3 4)
(rest '(1 2 3 4)) ; '(2 3 4)
(cdr '(one-item)) ; '()
```

# Supported Paradigms
## [Functional Programming](https://beautifulracket.com/funstacker/)
Racket encourages functional programming as it encourages designing functions so they are self contained. All the information that a function needs is passed in as input. Functions provide a return value. which entirely replaces the old value. 

## [Object Oriented Programming](https://docs.racket-lang.org/reference/mzlib_class.html)
Racket also supports Object Oriented Programming (OOP) as you can create classes and object in racket. Racket also supports inheritance, [polymorphism, abstraction](https://docs.racket-lang.org/ts-guide/types.html), and encapsulation, which are the four pillars of OOP. Therefore, Racket can support OOP, yet this is not the most efficient way to program in Racket. 

## Logic Programming
Racket supports logic programming through its implementation of the programming languages miniKanren and Racklog. Languages like [miniKanren](https://docs.racket-lang.org/minikanren/index.html), [Racklog](https://docs.racket-lang.org/racklog/), [Rosette](https://emina.github.io/rosette/index.html), and [Frog](https://docs.racket-lang.org/frog/index.html) support logic programming because they are designed to provide a declarative and constraint-based approach to programming, which is well-suited for solving problems that involve reasoning and searching through possible solutions.

## [Imperative Programming](https://beautifulracket.com/bf/an-imperative-expander.html)
Racket supports imperative programming through its core language and its standard library. Imperative programming is a programming paradigm where programs are composed of statements that change the program's state over time. Racket supports imperative programming through its support for mutable data structures, control structures, procedure definitions, input and output functions, and macros. This allows programmers to write programs that modify the program's state over time and perform different actions depending on the program's state.

## Language Oriented Programming
As stated in [Beautiful Racket](https://beautifulracket.com/appendix/why-lop-why-racket.html):
> Language-oriented program­ming (aka LOP) is the idea of solving a program­ming problem by making a new program­ming language, and then writing a program with the new language. Often, these “little languages” are known as domain-specific languages or DSLs. Language-oriented program­ming is really an inter­face-design tech­nique. It’s unbeat­able for tasks that demand minimum nota­tion while preserving maximum preci­sion. Minimum nota­tion = the only nota­tion is what you permit. There is nothing extra­neous. Maximum preci­sion = the meaning of that nota­tion is exactly what you say. There is no scaf­folding or boil­er­plate. LOP gets to the point like nothing else. Racket is ideal for LOP because of its macro system. Macros are indis­pens­able for making languages because they make compiler-style code trans­for­ma­tions easy. Racket’s macro system is better than any other.

# Under the Hood

Version 8.8 uses the [CS Compilation](https://docs.racket-lang.org/reference/implementations.html#%28tech._bc%29) modes. While the CS implementation of Racket supports machine code, machine-independent, interpreted, and JIT compilation modes, the [default](https://docs.racket-lang.org/reference/compiler.html) mode is a hybrid of the machine-code and interpreter mode. [The interpreter mode is used only for the outer contour of an especially large linklet, and machine-code mode is used for functions that are small enough within that outer contour. “Small enough” is determined by the PLT_CS_COMPILE_LIMIT environment variable, and the default value of 10000 means that most Racket modules have no interpreted component.](https://docs.racket-lang.org/reference/compiler.html)

Racket uses [garbage collection](https://docs.racket-lang.org/reference/eval-model.html#%28tech._garbage._collection%29) to manage memory. Its generational garbage collector divides the heap into multiple generations and scans it periodically to identify and free memory that is no longer in use. Racket's memory management system is designed to be efficient and automatic, allowing programmers to focus on writing code rather than worrying about memory allocation and deallocation. Additionally, Racket provides features for managing memory explicitly, such as the malloc and free procedures.

# Final Thoughts
Personally, Racket has been the most frustrating language I have programmed in so far. It is unlike any language I have learned so far in my academic career, which made it particularly hard to understand. There are also very limited resources on racket (especially ones that are easy to understand if you don't know what you're looking at). Personally, I do not believe that I will continue to program in Racket, unless it is completely necessary for a future job or project. 
