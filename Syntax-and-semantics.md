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
In any ```operation```, the ```operator``` goes before the ```operands```.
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
# Define
We can simply use ```define``` to declare any variables, functions, lists!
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
(define function1 (- 6 2))
(define function2 (/ 9 3))
(define function3 (+ function1 function2))
(- function3 2)
;Output: 5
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