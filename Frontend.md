# Frontend

This takes Racket module files, compiles and evaluates them. It returns the last expression in the source file.

## Inner workings

We can manipulate a Racket Program using Syntax Transformers (Macros). See [Macro By Example](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/wiki/Macro-Tutorial-By-Example) for a brief introduction of the macros we support or [Racket Docs](https://docs.racket-lang.org/guide/macros.html) for a more detailed introduction.

Currently our Racket Source Files get compiled into Modules. This returns a set of bindings after evaluation, as part of the specification of a module. The bindings are indicated by `#%provide` (i.e. export).

We assume that we want to return the last statement in a module:

```rkt
(module <name> <initial-import>
  ...
  <last-stmt> ;; return this as evaluation result in repl
)
```

To implement this, a sufficient workaround is to have a binding (in our case we use `repl-result`), and export it `(#%provide repl-result)`. After evaluation, we look up this binding to get our evaluation result. We create the binding by wrapping it in a `(define repl-result <last-stmt>)`

This is implemented in the[`repl` macro](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/2bad86dc21c9fff067296454d15f14d994dd491a/src/repl/rkt/repl-compiler.rkt).

## Further improvements

- Provide an interactive repl.
