# Journal Entry Week 2
**Python** is fairly simple. We don't need to declare **data types** for each variable we create!  
**Indentation** is important since {**curly brackets**} aren't be used to signify the scope of a block of code.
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
  
### Inherit class from a different file
Assume class ```dog``` is in the file ```Dogs.py``` and the child class ```smallDog``` is in a different file, we do:  
**1)**
```python
import Dogs
class smallDog(Dogs.dog):
    def __init__(self, name, weight, age):
        super().__init__(name, weight)
        self.age = age
```
**2)**
```python
from Dogs import dog
class smallDog(dog):
    def __init__(self, name, weight, age):
        super().__init__(name, weight)
        self.age = age
```
[Link to the source!](https://stackoverflow.com/questions/40237354/how-to-inherit-class-from-different-file)  
## Methods/Functions
### toString()
```python
def __str__(self):
        return f"Name: {self.name}\tWeight: {self.weight}"
```
### round()
Example: round a number to 2 decimal places.
```python
x = 2.475
print(round(x, 2))
```
Output:
```python
2.48
```
[Link for source here!](https://www.programiz.com/python-programming/methods/built-in/round)