We explored an evaluator implementation that first compiles the FEP program into our Bytecode representation, and then evaluates the Bytecode in a Virtual Machine. The implementation can be found [here](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/tree/master/src/virtual_machine)

# Compilation to Bytecode
During the compilation phase, we maintain a structure `ProgramState`, which is an interface defined in the following manner:
```typescript
interface ProgramState {
  nameToNameId: Map<string, number>;
  nameIdToName: string[];
  constIdToSExpr: SExpr[];
  closureIdToClosure: VMClosure[];
  topLevelClosure: VMClosure | undefined;
}
```

For `name`, the idea is that we want to form a bijection between all the names in the program (regardless of its scoping behaviour) and an integer identifier. The identifier is the bytecode form that will tell us what name it refers to during the runtime.

We also maintain a bijection between all the symbolic expressions to an ID, which will be evaluated during runtime, and also a bijection between the user-defined closures in the program and an ID. The idea is that we will not maintain the compiled program in a single array of compiled program, but multiple arrays of compiled program, with one per closure defined.

A closure is defined in the following manner:
```typescript
interface VMClosure {
  variant: EvalDataType.VMClosure;
  env: Environment | undefined;
  closureId: number;
  formals: number[];
  rest: number | undefined;
  body: CompiledProgram;
}
```

The `formals` and `rest` field corresponds to the id of the names of the `formals` in a Racket function.

## Compilation Specification

Let `->` be the FEP to Bytecode compilation function, and `.` be the append function. Let `PS` be the program state. For the list of Opcodes, refer [here](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/master/src/virtual_machine/opcodes.ts).
The following is a specification of the compilation from FEP to Bytecode:

### Literals
```
------------------------------- where PS.idToConst(<E id>) = (quote E) in SExpr form
(quote E) -> MAKE_CONST <E id>
```

### Variable reference
```
------------------------------------------- where PS.nameToId(x) = <x id>
(#%variable-reference x) -> GET_ENV <x id>
```

### Procedure and Applications
```
----------------------------------------------- where PS.idToClosure(<f id>) = the VM closure representing (#%plain-lambda (f) (E))
(#%plain-lambda (f) (E)) -> MAKE_FUNC <f id>


f -> fc, E1 -> s1, E2 -> s2, ... , En -> sn
------------------------------------------
(#%plain-app (f) ((E1) (E2) ... (En))) ->
fc.s1.s2. ... .sn.CALL n
```

### Local Binding
```
E1 -> s1, E2 -> s2, ... En -> sn, F1 -> t1, F2 -> t2, ... Fn -> tn
--------------------------------------------------------------------- where PS.idToName(<xi id>) = xi for all 1 <= i <= n
(let ([x1 E1] [x2 E2] ... [xn E3]) F1 F2 ... Fn) -> 
s1.s2. ... .sn.
EXTEND_ENV.
ADD_BINDING <xn id>.
ADD_BINDING <x(n-1) id>. 
... .
ADD_BINDING <x1 id>.
t1.t2. ... .tn


E1 -> s1, E2 -> s2, ... En -> sn, F1 -> t1, F2 -> t2, ... Fn -> tn
------------------------------------------------------------------ where PS.idToName(<xi id>) = xi for all 1 <= i <= n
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
```

### Conditionals
```
E1 -> s1, E2 -> s2, E3 -> s3
-------------------------------------------------- where S is the length of the current compiled program
(if (E1) (E2) (E3)) -> s1.JUMP_IF_FALSE ((|S| + 2) + |S2| + 1).s2.JUMP ((|S| + 4) + |S3|).s3
```

### Definitions
```
E -> s
--------------------------------------- where PS.nameToID(x) = <x id>
(define x (E)) -> s.ADD_BINDING <x id>

E -> s
----------------------------------------------------- where PS.nameToID(x) = <x id>
(define-syntax x (E)) -> s.ADD_SYNTAX_BINDING <x id>
```

### Sequencing
```
E1 -> s1, E2 -> s2, ... En -> sn
--------------------------------
(begin (E1) (E2) ... (En)) -> s1.s2. ... .s(n-1).POP_N (n - 1).sn

E1 -> s1, E2 -> s2, ... En -> sn
--------------------------------
(begin0 (E1) (E2) ... (En)) -> s1.s2. ... .sn.POP_N (n - 1)
```

### Assignment
```
E -> s
----------------------------------- where PS.nameToID(x) = <x id>
(set! x (E)) -> s.SET_ENV <x id>
```

# Execution of Bytecode
The Virtual Machine where the Bytecode is executed is formed in this way:
```typescript
class VirtualMachine {
  P: CompiledProgram;
  programState: ProgramState;
  OS: EvalResult[];
  env: Environment;
  closureId: number;
  PC: number;
  RTS: StackFrame[];
}
```

The Program State PS will not change, as this was changed only during the compilation process.
We represent these properties in this manner: `(OS, ENV, CID, PC, RTS)`. Let `=>` be the transition function from one state of the virtual machine to another, and `S` be the compiled program. 

## Execution Specification
The following is a specification of the execution of the bytecodes:

### Literals
```
S(PC) = MAKE_CONST <E id>
----------------------------- where s = PS.idToConst(<E id>)
(OS, ENV, CID, PC, RTS) => (s.OS, ENV, CID, PC + 1, RTS)
```

### Sequencing
```
S(PC) = POP_N n
------------------
(x1.x2. ... .xn.OS, ENV, CID, PC, RTS) => (OS, ENV, CID, PC + 1, RTS)
```

### Bindings

```
S(PC) = ADD_BINDING <x id>
-------------------------- where x = PS.idToName(<x id>)
(s.OS, ENV, CID, PC, RTS) => (OS, ENV[x <- s], CID, PC + 1, RTS)

S(PC) = ADD_BINDING <x id>
-------------------------- where x = PS.idToName(<x id>)
(OS, ENV, CID, PC, RTS) => (OS, ENV[x <- undefined], CID, PC + 1, RTS)

S(PC) = GET_ENV <x id>
------------------------- where s = ENV(PS.idToName(<x id>))
(OS, ENV, CID, PC, RTS) => (s.OS, ENV, CID, PC + 1, RTS)

S(PC) = SET_ENV <x id>
------------------------ where x = PC.idToName(<x id>), and ENV(x) != undefined
(s.OS, ENV, CID, PC, RTS) => (OS, ENV[x <- s], CID, PC + 1, RTS)
```

### Jump Instructions
```
S(PC) = JUMP addr
-------------
(OS, ENV, CID, PC, RTS) => (OS, ENV, CID, addr, RTS)

S(PC) = JUMP_IF_FALSE addr
---------------------- if s = true
(s.OS, ENV, CID, PC, RTS) => (OS, ENV, CID, PC + 1, RTS)

S(PC) = JUMP_IF_FALSE addr
--------------------------- if s = false
(s.OS, ENV, CID, PC, RTS) => (OS, ENV, CID, addr, RTS)
```

### Scoping
```
S(PC) = EXTEND_ENV
------------------------ where ENV' is an environment with ENV as parent
(OS, ENV, CID, PC, RTS) => (OS, ENV', CID, PC + 1, RTS)

S(PC) = END_SCOPE
---------------------- where ENV' is an environment with ENV as parent
(OS, ENV', CID, PC, RTS) => (OS, ENV, CID, PC + 1, RTS)
```

### Procedures and Applications
```
S(PC) = MAKE_FUNC <f id>
----------------------------- where PS.idToClosure(<f id>) = c
(OS, ENV, CID, PC, RTS) => ((ENV, c.ID, c.formals, c.rest, c.body).OS, ENV, CID, PC + 1, RTS)

S(PC) = CALL n
-------------------------- if rest = undefined
(xn. ... .x2.x1.(ENV', CID', formals, rest, body).OS, ENV, CID, PC + 1, RTS) => 
(<>, ENV'', CID', 0, (ENV, CID, PC + 1, OS).RTS)

Assign PS.body to be body
and where ENV'' = ENV'[f1 <- x1][f2 <- x2]...[fn <- xn]
and f1 ... fn are the list of formals


S(PC) = CALL n
-------------------------- if rest != undefined, and |formals| = m
(xn. ... .x2.x1.(ENV', CID', formals, rest, body).OS, ENV, CID, PC + 1, RTS) => 
(<>, ENV'', CID', 0, (ENV, CID, PC + 1, OS).RTS)

Assign PS.body to be body
and where ENV'' = ENV'[f1 <- x1][f2 <- x2]...[fm <- xm][r <- (x(m+1)...xn)
and f1 ... fn are the list of formals, and r is the name of the rest
```