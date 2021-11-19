Racket's Syntax and semantics are very different from Python and Javascript!
# Racket basic
## Comments
We use ```;``` or ```#|``` to write comments:
```racket
;This is a comment!

#|
Block
comments...
|#
```
## Code order
In _**any**_ ```operation```, the ```operator``` goes before the ```operands```.
```racket
;Basic Math
(+ 2 1)  ;2+1
(- 2 1)  ;2-1
(* 2 1)  ;2*1
(/ 2 1)  ;2/1
(+ (* 1 2) 3)  ;(1*2)+3

;Boolean
(and #t #f)  ;#f
(or #t #f)   ;#t
```
At the start of each program, we usually have ```#lang racket```.  
We can also use ```#lang slideshow``` to have additional shapes and colors.  
The ```result``` of an ```operation``` will always be _**automatically**_ printed to the terminal after the execution!
# Define
We can simply use ```define``` to **declare** any variables, lists, and functions!
## Define a variable
```racket
(define variable1 7)
variable1
;Output: 7

(define variable2 "Hello")
variable2
;Output: "Hello"
```
## Define a list
```racket
(define list1 '(1 2 3))
list1
;Output: '(1 2 3)
```
## Define a function
```racket
(define (function1 value)
  (+ value 1)
  )

(define (function2 value1 value2)
  (= value1 value2)
  )

(function1 3)    ;4
(function2 4 5)  ;#f
```
# Conditional statement
Most of the time we use ```cond``` to create a conditional statement:
```racket
(define (is-smaller number comparer)
  (cond
    [(< number comparer) "Smaller!"]
    [else "No! It's bigger!"]
    )
  )

(is-smaller 2 5)  ;"Smaller!"
(is-smaller 5 2)  ;"No! It's bigger!"
```
# Loop
In racket, we use ```recursion``` to loop!
```racket
(define (find-sum lst)
  (cond
    [(empty? lst) 0]
    [else (+ (first lst) (find-sum (rest lst)))]
    )
  )

(find-sum '(3 6 1))
;Output: 10
```
# List
We can use ```cons``` to add values into a list, or ```append``` to join two lists into one list:
```racket
(cons 4 '(1 2 3))       ;'(4 1 2 3)
(append '(1 2) '(3 4))  ;'(1 2 3 4)
```
# Slide Show
We can create shapes with colors with ```#lang slideshow``` in Racket:
```racket
#lang slideshow
(standard-fish 200 100 #:color "chartreuse")
;order: shape size color
```
![Fish](https://www.asumu.xyz/blog/img/posts/2018-03-31-making-the-most-of-lang-slideshow/pict_3.png)
# Read XML file
To read an XML file, we do:
```racket
(require xml)
(require xml/path)
(require rackunit)

;Loads the data and converts it to an X-expr
(define (load-xexpr path)
 (define cleaner (eliminate-whitespace '(property) not))
 (xml->xexpr (cleaner (document-element (read-xml/document (open-input-file path))))))

;Binds test1 to the X-expr.
;reading an XML file named test1
(define test1 (load-xexpr "test1.xml"))
```
## Extract information
We can use ```se-path*/list``` to extract all of the **entries** from a **playlist**, or all **resources** from a **producer**,... into a ```list```.
```racket
;return all entries from a playlist in test1.xml
(se-path*/list '(playlist) test1)  
;Output: '((entry ((in "6") (out "152") (producer "1"))))

;return the attribute value from entry 'in'
(se-path* '(entry #:in) test1)
;Output: "6"
```