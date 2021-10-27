# Data types, structures, and libraries
There are only 3 primary primitive **data types**: ```string```, ```number```, and ```boolean```. ```String``` and ```boolean``` are the same as other programming languages, but the ```number``` data type is different. We do not need to declare different variable types for different types of numbers (integer, double, float).   

**Array** in Javascript are kind of the same as in Java. It is used to store multiple values in a single variable.

Javascript contains helpful **libraries** and modules for us to use:
JQUERY, simplifies HTML, DOM, CSS - Good for Web Development.
REACT JS, helps developers build UI's - Most widely used and very "smart".
D3.js, document manipulations based on data - Supports HTML, CSS, SVG.
JEST is used for unit testing and integration testing in Javascript. It is quiet simple to implement and by following the Jest docs linked here you can set up simple equivalence tests.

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