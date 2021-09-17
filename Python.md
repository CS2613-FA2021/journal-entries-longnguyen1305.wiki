# Journal Entry Week 2
## Inheritance
### Create a Parent class:
Example: a class named ```dog```, with parameters ```name``` and ```weight```, and a ```getName``` method.
```python
class dog:
    def __init__(self, name, weight):
        self.name = name
        self.weight = weight

    def getName(self):
        return self.name
```
To create a ```dog``` and call the ```getName``` method, we do something like:
```python
newDog = dog("Bull", 10.5)
print(newDog.getName(), "is a good dog!")
```
And the output will be:
> Bull is a good dog!

### Create a Child class:
Example: a class named ```smallDog``` inherits the properties and methods from ```dog``` class:
```python
class smallDog(dog):
    def __init__(self, name, weight, age):
        super().__init__(name, weight)
        self.age = age
```
We use the ```super()``` function to make sure ```smallDog``` inherits ```name``` and ```weight``` from ```dog```.  
Notice we can simply add a new parameter ```age``` for ```smallDog``` like we did above!  
  
The source for the information above can be found [here](https://www.w3schools.com/python/python_inheritance.asp)!