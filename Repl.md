# Repl

This takes Racket module files, compiles and evaluates them. It returns the last expression in the source file.

## Inner workings

We can manipulate a Racket Program using Syntax Transformers (Macros). See [Racket Docs](https://docs.racket-lang.org/guide/macros.html) for an introduction. Currently our Racket Source Files get compiled into Modules. This returns a set of bindings after evaluation, as part of the specification of a module. The bindings are indicated by `#%provide` (i.e. export).

A sufficient workaround is to have a binding (in our case we use `repl-result`), and export it `(#%provide repl-result)`. After evaluation, we look up this binding to get our evaluation result. We assume the last statement to be the evaluated result, hence we wrap it in a `(define repl-result <last-stmt>)` which creates the binding.

We implement the[`repl` macro](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/2bad86dc21c9fff067296454d15f14d994dd491a/src/repl/rkt/repl-compiler.rkt). This transforms the user program, returning the evaluation result of the last statement.

## Further improvements

- Provide an interactive repl.
