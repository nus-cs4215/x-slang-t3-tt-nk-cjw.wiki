We currently have an [implementation of `MicroKanren`](https://github.com/nus-cs4215/x-slang-t3-tt-nk-cjw/blob/master/examples/kanren.rkt), which was ported over from [`gerbil-scheme`](https://cons.io) [(source)](https://github.com/kwannoel/gerbilKanren).

Different languages have different built-in language features, as such porting a script between similar languages may not be straightforward, as you have to think of ways to simulate such language features for compatibility.

Another approach is to leverage Language extensibility, which is a feature of Racket. We can easily extend language through the use of macros.

We demonstrate such a case by porting MicroKanren from **Gerbil Scheme** to our implementation of Racket.

To make the `kanren` program compatible we had to:

1. Wrap the source script in `module` form.

1. Add a binding for `eqv?`.

1. Introduce a `def` macro to support `def` from `gerbil`.
  
    ```
    (define-syntax def
      (lambda (stx)
        (syntax-case stx
            [('def (name args ...) body...+)
             ('define name
                      ('lambda (args ...) body...+))]
          [('def name body)
           ('define name body)])))
    ```
    

We now have a relational programming library at our disposal!