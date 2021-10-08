## Call functions from another file
```python
from PgFunctions import *
```
This simply means ```from file import function``` and a ```*``` means **all functions** from that file!
[Source here!](https://stackoverflow.com/questions/20309456/call-a-function-from-another-file)
## Split string into words and punctuations
```python
import re
keys = re.findall(r"[A-Za-z]+|\S", txt)
```
```re``` is **Regular Expressions**, which is "a special sequence of characters that uses a search pattern to find a string or set of strings" ([GeeksforGeeks](https://www.geeksforgeeks.org/regular-expression-python-examples-set-1/)). This function will find all words and any non-whitespace character and store them in an array. [Source here!](https://stackoverflow.com/questions/26588327/how-do-you-split-string-into-words-and-special-characters-in-python?fbclid=IwAR1lmtF34NRUJNVJxcxMRJsiD2cU9GGcRw4acvAtQfxM-3eqRdBJI1-krOQ)
## [Dictionary](https://www.programiz.com/python-programming/dictionary)
### Declare a dictionary
```python
myDict{}
myDict = {1: 'technology', 2: 'nature', 3: 'animal'}
```
### Return dictionary keys as a list
When we use function ```keys()```, we will get the list in this format:
```python
a = myDict.keys()
print(a)
Output:
dict_keys([1, 2, 3])
```
Therefore, to get a list/array of keys, we do:
```python
a = list(myDict.keys())
Output:
[1, 2, 3]
```
[Source here!](https://stackoverflow.com/questions/16819222/how-to-return-dictionary-keys-as-a-list-in-python)
## Arrays within an array
### Sort
If we want to sort an array according to the ```nth element``` in _**subarray**_, we do:
```python
sortData = data.copy()
if order == 'Ascending':
    sortData.sort(key = lambda x: x[1])
elif order == 'Descending':
    sortData.sort(key = lambda x: x[10], reverse = True)
```
This means we will sort the array based on the ```2nd element``` of the **subarray** in _ascending order_, or ```11th element``` of the **subarray** in _descending order_! [Source here!](https://www.geeksforgeeks.org/python-sort-list-according-second-element-sublist/)