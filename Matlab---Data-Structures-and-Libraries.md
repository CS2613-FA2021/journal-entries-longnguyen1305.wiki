## [Data Types](https://www.mathworks.com/help/matlab/data-types.html) and Data Structures
By default, MATLAB stores all **numeric variables** as double-precision ```floating-point``` values, although it has ```Integer``` values as well.  
[Text](https://www.mathworks.com/help/matlab/characters-and-strings.html) data is stored in ```character arrays``` and ```string arrays```.  
[Tables](https://www.mathworks.com/help/matlab/tables.html) is a data structure suitable for ```column-oriented``` or tabular data that is often stored as columns in a text file or in a spreadsheet. Each variable in a table can have a different data types!  
[Structures](https://www.mathworks.com/help/matlab/structures.html) is like a dictionary in Python:
### [Structures](https://www.mathworks.com/help/matlab/structures.html)
```matlab
data.x = 4.3;
data.y = 5.1;
data.title = 'PointA';
disp(data);

%{
Output:
x: 4.3000
y: 5.1000
title: 'PointA'
%}
```
And among many other data types, MATLAB _**accels**_ in ```graphing```!
## Libraries
MATLAB has a standard library that contains all the useful default [functions](https://www.tutorialspoint.com/matlab/matlab_commands.htm). We can remove variables from memory using the ```clear``` command, and check which variables are in memory using the ```who``` or ```whos``` command. The ```disp``` command that we always use to print is here too. Also, there are very useful functions such as ```length```, ```size```, ```max```, ```min```, ```sort```, and ```sum``` to help us do stuff with _arrays, matrices, and vectors_ **better**!  
Last but not least, there are functions for one of the most popular features of MATLAB, ```graphs```! We can use ```plot``` to generate a xy plot, ```grid``` to display gridlines, ```hold``` to freeze the current plot, and many other things! Example of a graph:  
![Example of a graph:](https://www.mathworks.com/help/examples/stats/win64/CreateanAddedVariablePlotExample_01.png)  
