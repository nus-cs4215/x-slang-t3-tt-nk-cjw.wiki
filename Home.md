# Racket Interpreter Developer Documentation

This document is intended for developers. It has been written in the hope that it might help future developers navigate through Racket Interpreter's source code.

![](images/overview-t.jpg)

Racket Interpreter takes Racket code, compiles it to FEP, interpretes it as Javascript, and runs it.

## Program flow

![](images/flow.png)

The first part is our compilation phase. We take programs (as Text), and pass it into our Reader. This parses it into Syntax, which is a *List Structure*. Next, we run this through our macro expander, to get fully evaluated programs (FEP).

Next is the evaluation phase, we take in the FEP obtained from compilation and evaluate it. This gives us a value, which is represented as a *List Structure* / *Primitive value*. Finally we print the output using the `Printer`, as Text.

# Key Components

## [Compiler](Compiler.md)

Compiler to compile Syntax to Fully Expanded Programs (FEP) using Syntax-transformers.

## [Evaluator](Evaluator.md)

Evaluator for Racket programs in FEP form.

## [Repl](Repl.md)

A CLI tool for running `*.rkt` files.

# Specifications

## [FEP](fep.md)

