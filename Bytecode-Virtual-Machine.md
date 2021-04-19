We explored an evaluator implementation that first compiles the FEP program into our Bytecode representation, and then evaluates the Bytecode in a Virtual Machine.

Let `->` be the FEP to Bytecode compilation function, and `.` be the append function.
The following is a specification of the compilation from FEP to Bytecode:
```
e1 -> s1, e2 -> s2, e3 -> s3
--------------------------------------------------
(if (e1) (e2) (e3)) -> s1.JUMP_IF_FALSE.s2.JUMP.s3


----


```