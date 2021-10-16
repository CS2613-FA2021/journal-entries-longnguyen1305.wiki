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