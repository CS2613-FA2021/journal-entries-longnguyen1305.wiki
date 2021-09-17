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