# Evaluator

There are 3 ways to evaluate our JS programs, transpilation and interpretation, and evaluation by compiling it to a bytecode and running it in the virtual machine.

## Transpilation

We transpile the entire Racket FEP program into Javascript, then use the Javascript runtime to evaluate and run the program.

The transpiler translates FEP into "main body" code, but the input given to the actual call to Javascript's `eval` has roughly 3 sections, the prologue, the main body, and the epilogue. The 3 sections are separated by 10 consecutive empty lines.

The prologue defines some helper functions used by the main body, then loads all the bindings in the Racket Environment so that the main body will be able to use them. Thus every time we evaluate the same Racket FEP, we might be calling `eval` on different code.

The main body is what the Racket code is compiled to by the transpiler. This is done by a simple graph transformation, mapping each FEP node to their corresponding equivalent in JS (e.g. `set!` gets compiled to `=`)

Finally, the epilogue reads out all the bindings that were loaded in, as well as all the newly created bindings made by the main body, so that we can reconstruct the correct state of the surrounding Environment after the FEP is evaluated.

## Interpretation

As the program runs, we interpret each fragment of Racket FEP code as Javascript, then run it.

The structure of the interpreter is pretty much identical to the meta-circular evaluator covered in CS1101S.

## Bytecode Virtual Machine
See [this](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/wiki/Bytecode-Virtual-Machine) section