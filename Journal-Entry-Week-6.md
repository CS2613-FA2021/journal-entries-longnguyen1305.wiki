# Data types, structures, and libraries
There are only 3 primary primitive **data types**: ```string```, ```number```, and ```boolean```. ```String``` and ```boolean``` are the same as other programming languages, but the ```number``` data type is different. We do not need to declare different variable types for different types of numbers (integer, double, float).   

**Array** in Javascript are kind of the same as in Java. It is used to store multiple values in a single variable.

Javascript contains many helpful **libraries** and modules for us. There are around 83 libraries and some popular JS [Libraries](https://kinsta.com/blog/javascript-libraries/) are: jQUERY is good for Web Development, REACT JS helps developers build UI's, JEST is used for unit testing and integration testing, and many others like D3.js, Node.js, Anime.js,...

# [Inheritance](https://www.w3schools.com/js/js_class_inheritance.asp)
To create a class inheritance, we use the ```extends``` keyword.
```javascript
class SmallDog extends Dog{
    constructor(name, weight, daysStaying){
        super(name, weight, daysStaying);
    }
    getCost(){
        let price = this.weight/10 * 19.99 * this.daysStaying/7 * 10 * 1.15;
        return(price);
    }
}
```
We use ```super()``` to get the attributes from the parent class.
# Comments
The syntax for comments is the same as Java.
```javascript
//what a wonderful world!
/**
This is fun!!!
We are the same :)
*/
```
# [Rounding](https://stackoverflow.com/questions/11832914/how-to-round-to-at-most-2-decimal-places-if-necessary)
To round a number, for example, to 2 decimal places:
```javascript
let number = 7/3;
return number.toFixed(2);
//Output
2.33
//Output without toFixed()
2.3333333333333335
```
# Loops and Conditional statements
Loops like ```while loop```, ```for loop``` and conditional statements like ```if-else```, ```switch``` have the same syntax as Java!  
[Switch Statement:](https://www.w3schools.com/js/js_switch.asp)
```javascript
switch(expression) {
  case x:
    //code
    break;
  case y:
    //code
    break;
  default:
    //code
}
```
# Asynchronous programming
We can use ```async``` function with ```Promise``` and ```await``` to do asynchronous programming!  
For example, to calculate the sum of a 2D array asynchronously, we do:
```javascript
async function addRow(row){
    let runningSum = 0;
    for(let i = 0; i < row.length; i++){
        runningSum += row[i];
    }
    return Promise.resolve(runningSum);
}//This function return a promise that will calculate the sum of a row of the 2D array.

async function getSumAsync(){
    var asyncStart = new Date().getTime();

    let promiseArray = [];
    for(let i = 0; i < matrix.length; i++){
        promiseArray[i] = addRow(matrix[i]);
    }

	await Promise.all(promiseArray).then(
	    rowSums => {
            let runningSum = 0;
	        for(let i = 0; i < rowSums.length; i++){
	            runningSum += rowSums[i];
	        }
            console.log("Async answer: " + runningSum);

            var asyncEnd = new Date().getTime();
            console.log("Time: " + (asyncEnd - asyncStart));
	    }
	);
	
}//This await Promise.all() do all the promises above at the same time!
```

# Supported Paradigms
JavaScript is a multi-paradigm programming language. It supports ```object-oriented```, ```functional```, and ```procedural``` programming.  
[JavaScript](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/First_steps/What_is_JavaScript?retiredLocale=vi) is a ```scripting language``` intended to be used alongside a mark-up language like HTML for adding functionality and interactivity to sites in the browser.  
### [Object-Oriented Programming](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/Object-oriented_JS)
JavaScript uses special functions called constructor functions to define and initialize objects and their features. In object-oriented programming, the application state is usually shared and colocated with methods in objects.
### [Functional Programming](https://opensource.com/article/17/6/functional-javascript)
It encourages us to write ```pure functions```, which help avoid shared state, mutable data, and side effects.  
[Functional programming](https://medium.com/javascript-scene/master-the-javascript-interview-what-is-functional-programming-7f218c68b3a0) is ```declarative rather than imperative```, and the application state flows through ```pure functions``` (opposite with object-oriented programming).
### [Procedural Programming](https://academind.com/tutorials/functional-vs-oop-vs-procedural)
JavaScript is a procedural programming language because it is all about writing ```procedures```. The program will execute the code in order.
## [Pass by value](https://www.javascripttutorial.net/javascript-pass-by-value/)
In JavaScript, all function arguments are always passed by value. Changes that we make to the arguments inside a function will not affect the passing variables that are from outside of the function.
## [Dynamically typed language](https://levelup.gitconnected.com/understanding-javascript-coercion-in-a-dynamically-typed-language-8807d6331fa2)
JavaScript does not require the explicit declaration of the variables before they’re used. Again, we **DO NOT** need to declare variable types when we declare a variable. JS variables can change type dynamically.