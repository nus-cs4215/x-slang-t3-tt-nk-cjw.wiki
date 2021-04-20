# Compiler

In general terms, a Compiler translates code written in one programming language to another. In Racket's context, this is done by composing Syntax Transformers. We pass in a Program as input to the composed Syntax transformer, and get back an FEP as output (note: this is a simplification, w/o considering error states).

## Compilation Components

![](images/compiler-dep-graph.svg)
*View the full graph [here](https://raw.githubusercontent.com/wiki/nus-cs4215/x-slang-t3-tt-nk-cjw/images/compiler-dep-graph.svg).*

The Compiler requires several core components:

1. Parser (Program -> Syntax)

    This parses the Program into Syntax, which we pass into our Syntax Transformers.

1. CompilerHost

    The `CompilerHost` is a Virtual File System which allows us to persist intermediate Compilation artifacts. This makes them available to the Compilation Environment. For instance, we load our Racket standard libraries and kernel into this host. Custom libraries can also be compiled and made available before compiling our main program (See [`testing`](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/2bad86dc21c9fff067296454d15f14d994dd491a/src/testing/test-runner.ts#L26) and [`repl`](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/2bad86dc21c9fff067296454d15f14d994dd491a/src/repl/repl.ts#L41).

1. Initial Compilation Environment

    The Initial Compilation Environment can be found [here](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/master/src/compiler/initial-compilation-environment.ts). It introduces the `module_core_transformer`.


## Compilation Process

![](images/compiler-flow.png)

The Compiler is responsible for the following phases:

1. Parsing input programs into Racket Syntax, represented as `SExpr`.

1. Syntax Transformation from `SExpr` to [Fully Evaluated Programs](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/wiki/Fully-Evaluated-Programs-Specification-(FEP)).

    ```
    [ INPUT: SExpr ] >> Compile -> expand_once -> module_core_transformer -> recursively compile >> [ OUTPUT: FEP ]
    ```

    This occurs via the `compile` function. It takes in the components mentioned in the previous section, and the `SExpr`. It then performs atomic syntax transformation, via `expand_once`, until we reach FEP or an erroring state. Valid programs are wrapped with `module` which binds to `module_core_transformer`. This gets invoked by the first call to `expand_once` This binding is supplied by the initial environment.
