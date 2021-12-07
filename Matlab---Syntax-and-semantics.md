MATLAB's Syntax and semantics are very different from Python, Javascript, and Racket!  
Same as Java, a ```semicolon``` indicates the **end of a statement**.  
We do not need to assign types when we declare a variable.
## [Comments](https://www.mathworks.com/help/matlab/matlab_prog/comments.html)
We use % and %{ and %} to write comments:
```matlab
%This is a comment!

%{
Block
comments
...
%}
```
## Printing
Printing can be performed by:
```matlab
disp("Hello!!");
%Output: Hello!!
```
## Basic Math and Booleans
In MATLAB, true is 1, false is 0.
```matlab
disp(5 + 5);
disp(5 - 5);
disp(1 >= 10);
disp(1 <= 1);

%{
Output:
10
0
0
1
%}
```
## [Arrays and Matrices](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html)
To declare an array and a matrix (2D array), we do:
```matlab
array = [5 6 7];
matrix = [1 2 3; 4 5 6; 7 8 9];
matrixPlus = matrix + 10;

disp(array);
disp(matrix);
disp(matrixPlus);

%{
Output:
  5 6 7

  1 2 3
  4 5 6
  7 8 9

  11    12    13
  14    15    16
  17    18    19
%}
```
### Access
In MATLAB, an array starts at ```index 1```.
To access the elements of an array or matrix, we follow the same coordinate format as other languages like ```row,column```:
```matlab
a = array(1);
b = matrix(1,2);
c = matrixPlus(1,3);

%{
a = 5
b = 2
c = 13
%}
```
## [Conditional Statements](https://www.mathworks.com/help/matlab/matlab_prog/conditional-statements.html)
```matlab
yourNumber = -3

if yourNumber < 0
    disp('Negative')
elseif yourNumber > 0
    disp('Positive')
else
    disp('Zero')
end

%Output: Negative
```

## [For loops](https://www.mathworks.com/help/matlab/ref/for.html)
MATLAB's syntax for ```for loops``` is very different:
```matlab
loopValues = [4 5 6];
for n = 1:3
    disp(loopValues(n))
end

%{
Output:
4
5
6
%}
```
## [Function](https://www.mathworks.com/help/matlab/ref/function.html)
To declare a function, we do:
```matlab
disp(functionName(10));

function returnValue = functionName(x)
    returnValue = x + 1; 
end

%Output: 11
```
## [Read matrix from file](https://www.mathworks.com/help/matlab/ref/readmatrix.html)
We can read from a .csv file and store its data in a matrix. Simply do:
```matlab
A = readmatrix("fileName.csv");
```
Data from all rows and columns in the .csv file is stored in matrix A now.