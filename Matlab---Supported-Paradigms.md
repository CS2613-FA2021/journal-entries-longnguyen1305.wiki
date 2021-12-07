[MATLAB](https://en.wikipedia.org/wiki/MATLAB) is a proprietary multi-paradigm programming language and numeric computing environment. It supports ```object-oriented```, ```functional```, ```logical```, and ```procedural programming```. MATLAB can be ```imperative```, and it _**passes**_ both ```by value``` and ```by pointer/reference```. We can use ```dynamic typing``` in MATLAB, and it supports ```polymorphism```, ```inheritance```, and ```multiple inheritances```.
## Object-oriented programming
MATLAB supports [object-oriented programming](https://en.wikipedia.org/wiki/MATLAB#Classes_and_object-oriented_programming) including classes, inheritance, pass-by-value semantics, and pass-by-reference semantics. We can create a ```class``` by:
```matlab
classdef Hello
    methods
        function greet(obj)
            disp('HelloWorld!')
        end
    end
end
```
And we can call its ```method``` by:
```matlab
>> x = Hello();
>> x.greet();
HelloWorld!
```
[Usually](https://www.mathworks.com/help/matlab/matlab_prog/avoid-unnecessary-copies-of-data.html), MATLAB uses ```pass-by-value``` semantics when passing arguments to functions and returning values from functions. Pass-by-Value semantics may cause **unnecessary copies of data**, but MATLAB has various techniques to avoid this. The advantage of pass-by-value is that we can avoid the **possibility of corrupting workspace variables** when an error occurs in a function passed a variable by reference.
## Imperative
MATLAB is an [imperative](https://en.wikipedia.org/wiki/Imperative_programming) language. Since MATLAB is optimized for ```procedural``` and ```imperative```, MATLAB focuses on _how_ a program operates. A MATLAB program is built from one or more procedures.
## [Weak dynamic typing](https://cvw.cac.cornell.edu/matlab/tips)
Since MATLAB is ```dynamic```, we do not need to declare the types of variables we use. Therefore, we can do things faster because the number of lines of code required to declare values, functions, and classes is reduced.
