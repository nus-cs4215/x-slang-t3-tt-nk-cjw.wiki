# Repl

This takes Racket source files, compiles and evaluates them.

## Inner workings

We provide a [`repl` macro](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/2bad86dc21c9fff067296454d15f14d994dd491a/src/repl/rkt/repl-compiler.rkt). This is applied to the incoming program, returning the evaluation result of the last statement.

## Further improvements

- Provide an interactive repl.
