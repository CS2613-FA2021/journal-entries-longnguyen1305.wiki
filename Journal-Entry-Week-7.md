# [Under the Hood](https://web.stanford.edu/class/cs98si/slides/overview.html)
We can use JavaScript to both ```script and program```! We mainly use JavaScript to ```embed executable code onto web pages```.   
We ```do not compile``` JavaScript code. There is an ```interpreter``` in the browser that reads the JavaScript code, interprets each line, and runs the code.   
Conveniently, it ```automatically``` **allocates** memory when we create objects and **frees** them when we finish using them! [Source here!](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management?retiredLocale=vi) Therefore, we do not have direct access to memory through javascript!  
JavaScript can also [control hardware](https://livebook.manning.com/book/javascript-on-things/chapter-1/1) through host-client, embedded JavaScript, and Node.js on single-board computers and within a browser.
# [Import/Export](https://stackoverflow.com/questions/38296667/getting-unexpected-token-export)
To do inheritance with multiple files, we do:
```javascript
//Dog.js
class Dog{
    ...
}
module.exports = {Dog}

//SmallDog.js
const dog = require("./Dog");
class SmallDog extends dog.Dog{
    ...
}
```
# Array
Declaring an array is the same as Java.  
Each element is indexed, with index 0 as the first value.  
We can get the length of an array by doing ```array.length```.
## Add elements
### [push()](https://www.w3schools.com/js/js_arrays.asp)
To add an element into an array, we simply do:
```javascript
const array = ["What", "a", "good"];
array.push("day");
//Output
array = ["What", "a", "good", "day"];
```
## Remove elements
### [Array splice()](https://www.w3schools.com/Jsref/jsref_splice.asp)
To remove an element off an array:
```javascript
let dogList = ['Spot, 15.5, 4', 'Rufus, 12, 3', 'Spot', 'Spot'];
dogList.splice(0, 1);
//Output
dogInfo = ['Rufus, 12, 3', 'Spot', 'Spot'];
```
# [split()](https://www.w3schools.com/jsref/jsref_split.asp)
To split a string into an array of substrings, we do:
```javascript
let dogInput = ['Spot, 15.5, 4', 'Rufus, 12, 3', 'Spot', 'Spot'];
let dogInfo = dogInput[0].split(", ");
//Output
dogInfo = ['Spot', '15.5', '4'];
```
# [Hash Table](https://www.freecodecamp.org/news/javascript-hash-table-associative-array-hashing-in-js/)
If we want to create a list of paired values, like ```dictionary``` in **python**, we can use Hash Table:
```javascript
let dict = {
  Long: "A+",
  Dave: "C"
}
```