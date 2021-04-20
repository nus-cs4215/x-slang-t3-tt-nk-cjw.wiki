# Compiler

The Compiler is responsible for the following phases:

1. Parsing input programs into Racket Syntax.

2. Syntax Transformation from Racket Syntax to [Fully Evaluated Programs](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/wiki/Fully-Evaluated-Programs-Specification-(FEP)).

## Compilation Components

![](images/compiler-dep-graph.svg)

**View the full graph [here](https://raw.githubusercontent.com/wiki/nus-cs4215/x-slang-t3-tt-nk-cjw/images/compiler-dep-graph.svg).**

The Compiler requires several core components:

1. `CompilerHost`

  The `CompilerHost` is a Virtual File System which allows us to persist intermediate Compilation artifacts. This makes them available to the Compilation Environment. For instance, we load our Racket standard libraries and kernel into this host. Custom libraries can also be compiled and made available before compiling our main program (See [`testing`](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/2bad86dc21c9fff067296454d15f14d994dd491a/src/testing/test-runner.ts#L26) and [`repl`](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/2bad86dc21c9fff067296454d15f14d994dd491a/src/repl/repl.ts#L41)

1. Initial Compilation Environment

1. Parser (Program -> Syntax)

![](images/compiler-flow.png).

## Compilation Components



# Dependency graph
