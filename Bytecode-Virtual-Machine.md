We explored an evaluator implementation that first compiles the FEP program into our Bytecode representation, and then evaluates the Bytecode in a Virtual Machine.

Let `->` be the FEP to Bytecode compilation function, and `.` be the append function.
The following is a specification of the compilation from FEP to Bytecode:
```
E1 -> s1, E2 -> s2, E3 -> s3
--------------------------------------------------
(if (E1) (E2) (E3)) -> s1.JUMP_IF_FALSE.s2.JUMP.s3

E1 -> s1, E2 -> s2, ... En -> sn
--------------------------------
(begin (E1) (E2) ... (En)) -> s1.s2. ... .s(n-1).POP_N (n - 1).sn

E1 -> s1, E2 -> s2, ... En -> sn
--------------------------------
(begin0 (E1) (E2) ... (En)) -> s1.s2. ... .sn.POP_N (n - 1)

--------
(#%plain-lambda (f) (E)) -> MAKE_FUNC <f id>

E1 -> s1, E2 -> s2, ... En -> sn, F1 -> t1, F2 -> t2, ... Fn -> tn
--------------------------------
(let ([x1 E1] [x2 E2] ... [xn E3]) F1 F2 ... Fn) -> 
s1.s2. ... .sn.
EXTEND_ENV.
ADD_BINDING <xn id>.
ADD_BINDING <x(n-1) id>. 
... .
ADD_BINDING <x1 id>.
t1.t2. ... .tn


E1 -> s1, E2 -> s2, ... En -> sn, F1 -> t1, F2 -> t2, ... Fn -> tn
--------------------------------
(letrec ([x1 E1] [x2 E2] ... [xn E3]) F1 F2 ... Fn) -> 
EXTEND_ENV.
ADD_BINDING_UNDEFINED <x1 id>.
ADD_BINDING_UNDEFINED <x2 id>.
 ... .
ADD_BINDING_UNDEFINED <xn id>.
s1.ADD_BINDING <x1 id>.
s2.ADD_BINDING <x2 id>. 
... .
sn.ADD_BINDING <xn id>.
t1.t2. ... .tn

----------
(quote E) -> MAKE_CONST <E id>

f -> fc, E1 -> s1, E2 -> s2, ... , En -> sn
------------------------------------------
(#%plain-app (f) ((E1) (E2) ... (En))) ->
fc.s1.s2. ... .sn.CALL n

-----------------------
(#%variable-reference x) -> GET_ENV <x id>

E -> s
----------------------
(set! x (E)) -> s.SET_ENV <x id>

E -> s
------------
(define x (E)) -> s.ADD_BINDING <x id>

E -> s
----------
(define-syntax x (E)) -> s.ADD_SYNTAX_BINDING <x id>
```