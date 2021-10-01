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