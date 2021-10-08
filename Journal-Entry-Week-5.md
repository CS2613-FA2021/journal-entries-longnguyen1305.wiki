# Overview
JavaScript is a cross-platform, object-oriented scripting language used to make interactive web pages.  
Java and JavaScript are **_kind of similar_** in terms of syntax although **_there are still differences!_**  
Some of the similarities include the use of ```{}``` to identify a block scope and ```;``` to mark the end of an instruction!
# [Classes](https://www.w3schools.com/js/js_class_intro.asp)
## Create a class and its methods
Kind of similar to Java, we do:
```javascript
class Dog{
    constructor(name, weight, daysStaying){
        this.name = name;
        this.weight = weight;
        this.daysStaying = daysStaying;
    }
    getName(){
        return this.name;
    }
}
```
### Override toString() function
Like Java, we can simply do:
```javascript
class Dog{
    //constructor and other methods here
    toString(){
        return "Name: " + this.name + "\tWeight: " + this.weight + "\tDays: " + this.daysStaying;
    }
}

const newDog = new Dog("Luck", 4, 2);
console.log(newDog.toString());
```
Output:
```
Name: Luck      Weight: 4       Days: 2
```
Or, we can also do:
```javascript
//class Dog here
const newDog = new Dog("Luck", 4, 2);
const puts = (...any) => console.log(...any.map(String));
puts(newDog);
```
To get the same output! [Source here!](https://stackoverflow.com/questions/6307514/is-it-possible-to-override-javascripts-tostring-function-to-provide-meaningfu)
# [Variables](https://www.w3schools.com/js/js_variables.asp)
There are 3 ways to declare a variable:
```javascript
var a = 1;
```
```var``` can be ```redeclared``` and _**not**_ have ```Block Scope```.  
_______________
```javascript
let b = 2;
```
```let``` **_cannot_** be ```redeclared``` and have ```Block Scope```.  
_______________

```javascript
const c = 3;
```
```const``` **_cannot_** be ```redeclared``` and have ```Block Scope```, and especially _**cannot be reassigned**_.  
