# Racket Interpreter Developer Documentation

This document is intended for developers. It has been written in the hope that it might help future developers navigate through Racket Interpreter's source code.

Racket Interpreter takes Racket code, compiles it to FEP, interprets it as Javascript, and runs it.

![](images/overview-t.jpg)

# Key Components

## [Compiler](Compiler.md)

Should be called macro expander if we're being pedantic. Compiles Syntax to Fully Expanded Programs (FEP) using syntax transformers and core transformers.

## [Evaluator](Evaluator.md)

Evaluator for Racket programs in FEP form.

## [Repl](Repl.md)

A CLI tool for running `*.rkt` files.

# Specifications

## [FEP](fep.md)