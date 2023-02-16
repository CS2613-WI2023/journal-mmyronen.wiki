# Syntax and Semantics
## [Variables](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)
It is considered good practice to avoid global variables, and instead use local variables. To declare local variables with `var`, `let`, or `const.`

### var

`var` is used to declare function/locally scoped variables in a function. However, if `var` is assigned outside of a function, then it becomes globally scoped. 

```
var greeter = "hey hi";

function newFunction() {
   var hello = "hello";
}
```
In the [example](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/) above, we can conclude that the variable greeter is globally scoped, while the variable hello is function scoped.

However, `var` becomes problematic when you redeclare a variable without meaning to. For [example](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/):
```
var greeter = "hey hi";
var times = 4;

if (times > 3) {
   var greeter = "say Hello instead"; 
}
```
If you knowingly redeclared greeter, then there is no problem. Though, if you did not remember that you had declared greeter before you might end up with a syntax error later on. This is especially important for longer, more complex code. 

### let

Instead of `var`, `let` is more preferrable for declaration of variables in most cases. First, `let` variables are block scoped, meaning you can only access them within the {} they were declared in. 
```
let greeting = "say Hi";
let times = 4;

if (times > 3) {
    let hello = "say Hello instead";
    console.log(hello);// "say Hello instead"
}
console.log(hello) // hello is not defined
```
As we can see in the [example](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/) above, accessing the variable outside of the if statement would result in an error as hello is not defined outside of the if statement. 

Another key thing about `let` variables is that they can be updated but not redeclared. 

AKA this is perfectly acceptable:
```
let greeting = "say Hi";
greeting = "say Hello instead";
```
but this would cause an error:
```
let greeting = "say Hi";
let greeting = "say Hello instead"; // error: Identifier 'greeting' has already been declared
```
Unless the variable is defined in different scopes, such as:
```
let greeting = "say Hi";
if (true) {
   let greeting = "say Hello instead";
   console.log(greeting); // "say Hello instead"
}
console.log(greeting); // "say Hi"
```

### const

`const` is used to declare local variables for constant values. Like `let` variables, `const` variables are also block scoped. However, const variables cannot be updated or re-declared. It should be noted that this does not apply for properties of objects (yet the object itself cannot be re-declared). For example:
```
const greeting = {
   message: "say Hi",
   times: 4
}
////This is not acceptable
greeting = {
   words: "Hello",
   number: "five"
} // error:  Assignment to constant variable.

////But we can do this
greeting.message = "say Hello instead"; //updates value of message
```
It is [good practice](https://www.w3schools.com/js/js_best_practices.asp) to declare objects and arrays with `const` to not make any accidental changes.

### [Hoisting of Variables](https://www.freecodecamp.org/news/var-let-and-const-whats-the-difference/)

It should be noted that `var` variables are hoisted to the top of their scope and initialized to a value of undefined. `let` and `const` variables are also hoisted at the top but are not initialized.

### [Automatic Type Conversions](https://www.w3schools.com/js/js_best_practices.asp)

JavaScript is loosely typed so it is important to understand that a variable's data type can be changed. For example:
```
let x = "Hello";     // typeof x is a string
x = 5;               // changes typeof x to an integer

//during mathematical operations JavaScript can turn numbers into stings or NaN
let x = 5 + 7;       // x.valueOf() is 12,  typeof x is an integer
let x = 5 + "7";     // x.valueOf() is 57,  typeof x is a string
let x = 5 - 7;       // x.valueOf() is -2,  typeof x is a number
let x = 5 - "7";     // x.valueOf() is -2,  typeof x is a number
let x = "5" - 7;     // x.valueOf() is -2,  typeof x is a number
let x = 5 - "x";     // x.valueOf() is NaN, typeof x is a number
```
## [Comparisons](https://www.w3schools.com/js/js_best_practices.asp)

To avoid syntax errors `===` should be used to compare values as it always compare both types and values. Meanwhile `==` converts to matching types before comparison of values. 

## [Classes](https://www.w3schools.com/js/js_classes.asp)
A class is a template for JavaScript objects. To create a class in JavaScript the keyword `class` must be used. The class must also have a constructor. For example:
```
class Horse{
   constructor(material, width, cost){
      this.material = material;
      this.width = width;
      this.cost = cost;
   }
}
```

To use a class, you can use the class to create objects. If you are using the class in another class or file (such as a driver) you must import it:
```
import { Horse } from "./Horse.js";

const h2 = new Horse("Callie", 3, 102, new Saddle("Leather", 50, 75));
```
Note that if you import a class, you must also use the key word export when creating a class:
```
export class Horse{...}
```

## [Accessor and Mutator Methods](https://www.programiz.com/javascript/getter-setter)

Accessor and mutator methods (aka setters and getters) are used to access and change properties of an object. 

```
get getName() {
    return this.name;
}

set setName(newName){
     this.name = newName;
}
```

## [Output and Formatting](https://www.howtogeek.com/devops/ways-to-format-console-output-in-javascript/)
`console.log()` is used to output to the console. Variables can be output to console using [template literals](https://www.digitalocean.com/community/tutorials/understanding-template-literals-in-javascript) `${variable}`. For example:
```
async function haircut(name, duration){
   ...
   console.log(`Starting to cut ${name}'s hair!`);
   ...
}  
```

# Data Structures and Libraries

## Arrays
As stated in the variables portion of this page, arrays should always be declared with the key word `const`. There are three ways to declare an array in JavaScript with the following [syntax](https://www.w3schools.com/js/js_arrays.asp):
```
const arr1 = [] // creates empty array
const arr2 = [item1, item2, ...] // creates an array with objects  
const arr3 = new Array() // creates empty array similar to arr1
const arr4 = new Array(item1, item2, item3, ...) // creates an array similar to arr2
```
It should be noted that arr2 and arr4 initialize an an instance of an Array object, while arr1 and arr3 create an array [literal](https://www.codecademy.com/forum_questions/5278dd0a548c359b4400ba12#:~:text=They%20are%20fundamentally%20similar.,the%20scenes%20for%20the%20literal).), however there is no difference other than the syntax.

It should also be noted that spaces and line breaks are not important thus a declaration can span multiple lines such as:
```
const arr = [
   item1, 
   item2, 
   ...
];  
```
If an empty array is declared, then values can be assigned afterwards using the index:
```
const arr1[0] = "item 1";
const arr1[2] = "item 2";
```
Some important [notes](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array) about Arrays in JavaScript:
* JavaScript arrays are resizable (meaning you do not have to declare the length when initializing the array)
* Arrays can contain a mix of different data types
* The index always starts at 0
* Array copy operations create shallow copies

[2D arrays](https://www.freecodecamp.org/news/data-structures-in-javascript-with-examples/#arrays), or multidimensional arrays can also be declared in JavaScript.
```
const arr = [
    [1,2,3],
    [4,5,6],
    [7,8,9],
]
```

Useful Array methods:
* `arr.includes('element')` searches an array for an element and returns true if the element is in the array, or false if the element is not in the array
* `arr.length` returns the length of the array
* `arr.pop()` removes the last element of the array (can be assigned to a variable also `var x = arr.pop)(`
* `arr.push('element')` adds an element to the end of the list
*`arr.splice(start, deleteCount, item1, item2, itemN)` If deleteCount = 0, then items will be added starting at index 'start'. If deleteCount > 0, then the items will replace the the number of deleted elements and replace with the new elements 

## Object (hash tables)
A collection of key - value pairs. [Syntax](https://www.freecodecamp.org/news/data-structures-in-javascript-with-examples/#stacks):
```
const obj = {
    key1: "item1",
    key2: "item2",
    key3: "item3"
}
```
Objects should be declared with `const` and then use curly braces to declare the object containing key-value pairs separated by a semi-colon.

## [Other Data Structures](https://www.freecodecamp.org/news/data-structures-in-javascript-with-examples/)
JavaScript supports many different data structures including:
*Stacks
*Queues
*Singly Linked Lists & Doubly Linked Lists
*Trees
*Heaps
*Graphs

# Supported Paradigms

## [Declarative Programming](https://dev.to/alamin__yusuf/paradigms-in-javascript-1m31)
Functional programming mainly uses small ([pure](https://www.infoworld.com/article/3613715/what-is-functional-programming-a-practical-guide.html)) functions to solve a problem. Functional programming [does not](https://opensource.com/article/17/6/functional-javascript) use loops, variable declarations, void functions, object mutations, and such to solve problems.  JavaScript supports functional programming. JavaScript functions can involve closures and lambdas to achieve a certain task in a functional way as well. For [example](https://dev.to/alamin__yusuf/paradigms-in-javascript-1m31):
```
const developers = [
  {
    name: "James",
    yearsOfExperience: 2,
    language: "javascript",
  },
  {
    name: "Adam",
    yearsOfExperience: 5,
    language: "javascript",
  }
];

function listDevelopers() {
  developers.forEach((developer) => {
    const { name, experience_year, language } = developer;
    console.log(
      `${name} has ${yearsOfExperience} years of experience in ${language}`
    );
  });
}

function closure() {
  const name = "Carl";
  return function greeting() {
    return "Hello" + name;
  };
}
```

## Imperative Programming
JavaScript also supports procedural programming and object oriented programming.

### Procedural Programming 
[Procedural programming](https://subscription.packtpub.com/book/programming/9781838641917/13/ch13lvl1sec03/javascript-paradigms) uses a top-down approach to programming. It solves each problem step by step, but can cause limitations when used on bigger, more complex problems, as the code may not be [reusable or scalable](https://dev.to/jjablonskiit/functional-vs-object-oriented-vs-procedural-programming-2lc5).

This is an [example](https://dev.to/vcpablo/javascript-from-procedural-to-functional-3cp6) of procedural programming in JavaScript.
```
const JUNIOR_AVERAGE_SALARY = 7000
const MID_AVERAGE_SALARY = 10000
const SENIOR_AVERAGE_SALARY = 13000

for(let developer of developers) {
  let lastThreeMonthsTotalEarnings = 0

  for(let earning of developer.earnings) {
    lastThreeMonthsTotalEarnings += earning.amount
  }

  developer.averageSalary = lastThreeMonthsTotalEarnings / 
  developer.earnings.length

  if(developer.level === 'junior') {
    if(developer.averageSalary === JUNIOR_AVERAGE_SALARY) {
      developer.averagePosition = 'equal'
    } else if(developer.averageSalary > JUNIOR_AVERAGE_SALARY) {
      developer.averagePosition = 'above'
    } else {
      developer.averagePosition = 'below'
    }
  }

  if(developer.level === 'mid') {
    if(developer.averageSalary === MID_AVERAGE_SALARY) {
      developer.averagePosition = 'equal'
    } else if(developer.averageSalary > MID_AVERAGE_SALARY) {
      developer.averagePosition = 'above'
    } else {
      developer.averagePosition = 'below'
    }
  }

  if(developer.level === 'senior') {
    if(developer.averageSalary === SENIOR_AVERAGE_SALARY) {
      developer.averagePosition = 'equal'
    } else if(developer.averageSalary > SENIOR_AVERAGE_SALARY) {
      developer.averagePosition = 'above'
    } else {
      developer.averagePosition = 'below'
    }
  }
}
```

### Object Oriented Programming
In general, OOP has more [reusability](https://subscription.packtpub.com/book/programming/9781838641917/13/ch13lvl1sec03/javascript-paradigms) than procedural programming. It also [eliminates redundancy ](https://dev.to/alamin__yusuf/paradigms-in-javascript-1m31) in code. This is an example of OOP in JavaScript.
```
import { Horse } from "./Horse.js";

export class RaceHorse extends Horse {
    constructor(name, age, costToRent, saddle, won){
        super(name, age, costToRent, saddle);
        this.won = won;
    }
    
    get getNumWins(){
        return this.won;
    }

    anotherWin(){
        this.won += 1;
    }

    getSaddle(){
        return this.saddle;
    }

    getHorseInfo(check){
        if(check === true){
            return (super.getHorseInfo() + "\n\tRaces won: " + this.won);
        } 
        else if(check === false){
            return super.getHorseInfo();
        }
    }

    getLessonCost(){
        if(this.won>=3){
            return new Intl.NumberFormat('en-CA', { style: 'currency', currency: 'CAD' }).format(super.getCostToRent*1.33*this.won);
        }
        else{
            return super.getCostToRent();
        }
    }

}
```

### Inheritance
Inheritance is supported by JavaScript and is one of the core concepts of [OOP](https://stackify.com/oop-concept-inheritance/#:~:text=Inheritance%20is%20one%20of%20the,set%20of%20attributes%20and%20methods.). You must export the parent class, and import it into the child class ([refer to the classes portion](https://github.com/CS2613-WI2023/journal-mmyronen/wiki/JavaScript)). You must also use the keyword `extends` in the child class. The constructor uses the keyword `super` to inherit the properties from the parent class. `super` can also be used to inherit functions. 
```
import { Horse } from "./Horse.js";

class RaceHorse extends Horse {
    constructor(name, age, costToRent, saddle, won){
        super(name, age, costToRent, saddle);
        this.won = won;
    }

    ...
    
    getHorseInfo(check){
        if(check === true){
            return (super.getHorseInfo() + "\n\tRaces won: " + this.won);
        } 
        else if(check === false){
            return super.getHorseInfo();
        }
    }
}

```
Multiple inheritance is genrally not accepted. However, [mixins](https://rasaturyan.medium.com/multiple-inheritance-in-javascript-es6-4999e4b6584c) may be used extend classes combined together. 

## Asynchronous Programming
Asynchronous programming allows us to run multiple tasks at the same time. This is especially helpful when you have a potentially long running task, but want to run other tasks [simultaneously](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Asynchronous/Introducing).  

To implement asynchronous programming in JavaScript, you must use the key word `async` when making a function. This function will be called and then returns a Promise. You can call an asynchronous function multiple times, at the same time, and then `await` your Promise. This is an example of asynchronous programming:
```
async function haircut(name, duration){
    return new Promise(resolve => {
        console.log(`Starting to cut ${name}'s hair!`);
        setTimeout(() => {
            resolve(console.log(name + " has a brand-new haircut!"))
        }, duration)
    })

}

async function Salon(){
    const names = ["Ed", "Jo", "Rose", "Katie", "David", "Kristin"];
    const times = [4000, 5000, 10000, 6500, 2500, 4500];
    
    const [call1, call2, call3, call4, call5, call6] = await Promise.all([
        haircut(names[0], times[0]),
        haircut(names[1], times[1]),
        haircut(names[2], times[2]),
        haircut(names[3], times[3]),
        haircut(names[4], times[4]),
        haircut(names[5], times[5])
    ]);

    console.log("All hair cuts are done now!");

}

Salon();
```

# [Under the Hood](https://blog.bitsrc.io/javascript-under-the-hood-632ccae06b27)
JavaScript uses a JavaScript language to convert JS code into machine level language. There are many different JavaScript Engines but some popular ones are Chakra (Microsoft IE/Edge), SpiderMonkey (FireFox), V8 (Chrome, NodeJS). 

An example of how this works: 
![JavaScript Engine V8](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*t90aAbr94kX-jIon-JfOSg.jpeg)

1) A **parser** identifies and classifies various parts of the program (looks for functions, variables, etc. using keywords)
2) **AST (Abstract Syntax Trees)** then constructs a tree-like structures based on the classification from the parser
3) The tree is passed off to the **interpreter** which produces bytecode. This bytecode can be used by the computer so the user does not have to wait
4) At the same time, the **profiler** looks for any optimizations.
5) Input from the profiler is then passed to the **compiler** which produces optimized low-level code such as Machine Code, which replaces the byte code.

## Other Info
* JavaScript is a scripting language, as the name implies. 
* JavaScript is mainly used for web development in combination with html, however many [non-browser environments](https://developer.mozilla.org/en-US/docs/Web/JavaScript) use it such as Node.js.
* JavaScript uses [garbage collection](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management) (a form of automatic memory management) to monitor memory allocation.
* You cannot directly access memory through the language

# Final Thoughts

JavaScript is a fun, yet a possibly frustrating language when first starting out. I would like to expand my knowledge in JavaScript and continue on to learn html for web development.
