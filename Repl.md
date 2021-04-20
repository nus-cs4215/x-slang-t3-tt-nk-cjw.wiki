# Repl

This takes Racket module files, compiles and evaluates them. It returns the last expression in the source file.

## Inner workings

We provide a [`repl` macro](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/2bad86dc21c9fff067296454d15f14d994dd491a/src/repl/rkt/repl-compiler.rkt). This transforms the user program, returning the evaluation result of the last statement.

## Further improvements

- Provide an interactive repl.
