*Note: Examples here can be found in `src/demo/macros`*

Learn by macros (re)implementing the following macros.

We start off by defining a simple function which performs addition.

```
(module add '#%builtin-base-lang
  (define add
    (#%plain-lambda (a b)
      (+ a b)))

  (add 1 2)
  )
```

It is cumbersome to use `#%plain-lambda` whenever we want to implement a function.

We want to introduce function syntax:

```
(defun add (a b)
    (+ a b))
```

This makes declaring functions more ergonomic.

The first attempt is rather primitive:
```racket
; Defun which supports a single body statement
(module add '#%builtin-base-lang
    (define-syntax defun
    (#%plain-lambda (stx)
                    (let ([func-name (car (cdr stx))]
                            [args (car (cdr (cdr stx)))]
                            [body (car (cdr (cdr (cdr stx))))])
                        (console-log func-name)
                        (console-log args)
                        (console-log body)
                        (list 'define func-name
                            (list '#%plain-lambda args body)))))

    (defun add (a b)
    (+ a b)) ; Only 1 body statement

    (add 1 2)
)
```

We extract various parts of the syntax manually (see `let` bindings for `func-name`, `args`, `body`), and reconstruct the `#%plain-lambda` declaration we saw above.

The next level up is to allow more than 1-body statement:
```racket
;; Multi body stmts
(module add '#%builtin-base-lang
  (define-syntax compile-log
    (#%plain-lambda (stx)
      (console-log (car (cdr stx)))
      '0))

  (compile-log ===================)
  (compile-log COMPILE-PHASE-BEGIN)
  (compile-log ===================)

  (define-syntax defun
    (#%plain-lambda (stx)
      (console-log)
      (let ([func-name (car (cdr stx))]
            [args (car (cdr (cdr stx)))]
            [body (cdr (cdr (cdr stx)))])
        (console-log 'func-name: func-name)
        (console-log)
        (console-log 'args: args)
        (console-log)
        (console-log 'body body)
        (console-log)
        (let ([defun-stx
          (list 'define func-name
            (list '#%plain-lambda args (cons 'begin body)))])
          (console-log 'Generated-syntax: defun-stx)
          (console-log)
          defun-stx))))

  (console-log)
  (console-log '================)
  (console-log 'EVAL-PHASE-BEGIN)
  (console-log '================)


  (defun add (a b)
    (console-log a) ; Multiple
    (console-log b) ; statements
    (+ a b))        ; returning the last one.

  (compile-log =================)
  (compile-log COMPILE-PHASE-END)
  (compile-log =================)

  (add 1 2)
)
```

However, you can see how imperative and unmaintainable this code could be, especially to the uninitiated.

As such, we introduce a new syntax transformer, `quasiquote`, which allows us to declare macros more elegantly:

```racket
(module add '#%builtin-base-lang
  (#%require /libs/racket/base)
  (define-syntax compile-log
    (#%plain-lambda (stx)
      (console-log (car (cdr stx)))
      '0))

  (compile-log ===================)
  (compile-log COMPILE-PHASE-BEGIN)
  (compile-log ===================)

  ;; From the previous section we can examine the generated syntax:
  ;; (define add__
  ;;   (#%plain-lambda (a b) (begin (console-log a) (console-log b) (+ a b)))
  ;;   )
  ;;
  ;; Defun with quasiquote
  (define-syntax defun
    (#%plain-lambda (stx)
      (console-log 'Input-syntax:)
      (console-log stx)
      (console-log)
      (let ([func-name (car (cdr stx))]
            [args (car (cdr (cdr stx)))]
            [body (cdr (cdr (cdr stx)))])
        (let ([defun-stx
          ~(define ,func-name
            (#%plain-lambda ,args ,(cons 'begin body)))])
          (console-log 'Generated-syntax: defun-stx)
          (console-log)
          defun-stx))))

  (console-log)
  (console-log '================)
  (console-log 'EVAL-PHASE-BEGIN)
  (console-log '================)

  (defun add (a b)
    (console-log a)
    (console-log b)
    (+ a b))

  (compile-log =================)
  (compile-log COMPILE-PHASE-END)
  (compile-log =================)

  (console-log (add 1 2))
)
```

This closely matches what we expect to see generated, however we still have imperative code. It occurs when we try to extract out parts of the Syntax - the `func-name`, `args` and `body`.

Hence we provide another language feature: pattern matching. This is enabled via introducing yet another syntax transformer, `syntax-case`, which pattern matches on syntax, to deconstruct it into constituent parts, and reconstruct it in the form we declare:

```racket
(module add '#%builtin-base-lang
  (#%require /libs/racket/base)
  (define-syntax compile-log
    (#%plain-lambda (stx)
      (console-log (car (cdr stx)))
      '0))

  (compile-log ===================)
  (compile-log COMPILE-PHASE-BEGIN)
  (compile-log ===================)

  ;; From the previous section we can examine the generated syntax:
  ;; (define add__
  ;;   (#%plain-lambda (a b) (begin (console-log a) (console-log b) (+ a b)))
  ;;   )
  ;;
  ;; Defun with syntax-case
  (#%require /libs/racket/private/syntax-case)
  (define-syntax defun
    (#%plain-lambda (stx)

      (console-log)
      (console-log 'Input-syntax: stx)
      (console-log)
      (console-log 'Generated-syntax: (syntax-case stx
        [('defun f (args ...) body ...+)
        ('define f
          ('#%plain-lambda (args ...) body ...+))]))
      ))

  (defun add (a b) (+ a b))

  (compile-log =================)
  (compile-log COMPILE-PHASE-END)
  (compile-log =================)

  (console-log)
  (add 1 2)
)
```