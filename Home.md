# Racket Interpreter Developer Documentation

This document is intended for developers. It has been written in the hope that it might help future developers navigate through Racket Interpreter's source code.

Racket Interpreter takes Racket code, compiles it to FEP, interprets it as Javascript, and runs it.

![](images/overview-t.jpg)

## Program flow

![](images/flow.png)

The first part is our compilation phase. We take programs (as Text), and pass it into our [`Reader`](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/master/src/reader/reader.ts). This parses it into Syntax, which is a *List Structure*. Next, we run this through our macro expander, to get fully evaluated programs (FEP).

Next is the evaluation phase, we take in the FEP obtained from compilation and evaluate it. This gives us a value, which is represented as a *List Structure* / *Primitive value*. Finally we print the output using the [`Printer`](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/master/src/printer/printer.ts), as Text.

# Key Components

## [Compiler](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/wiki/Compiler)

Should be called macro expander if we're being pedantic. Compiles Syntax to Fully Expanded Programs (FEP) using syntax transformers and core transformers.

## [Evaluator](Evaluator)

Evaluator for Racket programs in FEP form.

## [Repl](Repl)

A non-interactive repl for compiling and running `*.rkt` source files.

# Specifications

## [FEP](fep)

A [Full Expanded Program (FEP)](fep.md) is produced at the end of the Compiler Phase (if no error occurs). This gets evaluated by the [Evaluator](Evaluator.md).

## Syntax

See this [document](https://www.overleaf.com/project/601ca2d9130d22835c6c5357).

# Misc
Our slides used when presenting to the CS4215 AY20/21 Sem 2 cohort can be found [here](https://docs.google.com/presentation/d/1hgKo9DvKbC6hLd53lOCuMB66Lx-zycRfMBpe18J46Ec/edit?usp=sharing).