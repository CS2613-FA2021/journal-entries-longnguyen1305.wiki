# [Overall](https://web.stanford.edu/class/cs98si/slides/overview.html)
We can use JavaScript to both ```script and program```! We mainly use JavaScript to ```embed executable code onto web pages```.   
We ```do not compile``` JavaScript code. There is an ```interpreter``` in the browser that reads the JavaScript code, interprets each line, and runs the code.   
Conveniently, it ```automatically``` **allocates** memory when we create objects and **frees** them when we finish using them! [Source here!](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Memory_Management?retiredLocale=vi)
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