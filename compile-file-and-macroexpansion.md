## Reading strings/files and invoking the compiler

Needless to say, sbcl is an ANSI compliant common lisp. So the first part of the compiler is `read`-ing and `compile`ing the source code, or `compile-file` source code (which is almost equivalent).

sbcl's `compile-file` has `:block-compile` keyword option inherited from cmucl. Block compilation is a method that inlines functions within a certain range of the code surrounded by `(declaim (start-block name)) ... (declaim (end-block api))`. This is currently disabled, the reason is discussed [here](https://sourceforge.net/p/sbcl/mailman/message/3493226/). Without inlining, it forces passing/returning float values only in the boxed (tagged) representation which is slow. There are several ways to achieve the same functionality: inlining or using `labels`.

`compile-file` has other options, see the [[original documentation|compile-file]].

## macro expansion

* macroexpand [ANSI]
* macroexpand-1 [ANSI]
* compiler-macroexpand [ANSI]

Note that macroexpansion is intertwined with other compiler internals, such as `ir1-transform`. This observation follows from the fact that the `&environment` variable recognizes the variables types, including the inferred ones.
