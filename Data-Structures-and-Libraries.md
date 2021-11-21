## [Datatypes](https://docs.racket-lang.org/guide/datatypes.html)
There are several built-in **datatypes** in Racket, and most of the time we use ```numbers```, ```booleans```, ```strings```, ```lists```, and ```procedures```.
## [Data Structures](https://beautifulracket.com/explainer/data-structures.html)
Racket provides many built-in **data structures** for us to use: ```pair```, ```list```, and ```vector```.
### Pair
We join **two** arbitrary values to create **a pair**, and we use ```cons``` to do so:
```racket
(cons 8 9)
;Output: '(8 . 9)
```
### List
A list holds any number of values. It is a **combination of pairs** (made from a sequence of linked pairs), a **linked list** data structure. Therefore, similar to a ```linked list```, a ```list``` finishes with ```null``` element.  
We can use multiple ```cons``` (typically in a ```recursion```) to construct a list:
```racket
(define list1 '(1 2 3 4 5))
list1
(cons 1 (cons 2 (cons 3 (cons 4 (cons 5 null)))))

;Output:
;'(1 2 3 4 5)
;'(1 2 3 4 5)
```
### Vector
**Vector** is a fixed-length ```array``` of values. It supports constant-time access and update of elements. It is written using a ```#``` instead of ``` ` ```, and the output is _**similar**_ to a list but with the addition ```#```.
```racket
(define vect1 #(1 2 3 4 5))
vect1

;Output: '#(1 2 3 4 5)
```
## [Libraries](https://beautifulracket.com/explainer/lang-line.html)
Racket combines ```language variations``` and ```module support``` to allow users to **access different parts of the language** and **take advantage of other people's code and tools**.  
The **language variation** is the ```#lang``` at the start of any program. We normally have ```#lang racket``` to write basic Racket programs with basic operations. ```#lang slideshow``` is another **language** that let us program with ```shapes and colors``` in the **slideshow** ```module```.
