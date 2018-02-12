This is my personal memo for understanding the internals of SBCL's python compiler. It may contain wrong observations.

## Reading strings/files and invoking the compiler

Needless to say, sbcl is an ANSI compliant common lisp. So the first part of the compiler is `read`-ing and `compile`ing the source code, or `compile-file` source code (which is almost equivalent).

sbcl's `compile-file` has `:block-compile` keyword option inherited from cmucl. Block compilation is a method that inlines functions within a certain range of the code surrounded by `(declaim (start-block name)) ... (declaim (end-block api))`. This is currently disabled, the reason is discussed [here](https://sourceforge.net/p/sbcl/mailman/message/3493226/). Without inlining, it forces passing/returning float values only in the boxed (tagged) representation which is slow.

There are several ways to achieve the same functionality, which is `(declare (inline ..))` and using `labels`.

## macro expansion

* macroexpand [ANSI]
* macroexpand-1 [ANSI]
* compiler-macroexpand [ANSI]

Note that macroexpansion is intertwined with other compiler internals, such as `ir1-transform`. This observation follows from the fact that the `&environment` variable recognizes the variables types, including the inferred ones.

## `sb-int:info` structure

all compiler information is stored in a so-called `info` database.
The API for accessing this database is `(sb-int:info category kind name)` e.g. `(sb-int:info :function :info 'make-list)`.

In the source code I saw following combinations:

* category `:function`: kind: `:source-location` `:type` `:where-from` `:kind` `:info` `:macro-function` `:compiler-macro-function` `:emitted-full-calls` `:ir1-convert` `:source-transform` `:inlinep` `:assumed-type` `:inline-expansion-designator`
* category `:variable`: kind: `:source-location` `:type` `:declaration` `:where-from` `:variable-tls` `:always-bound`
* category `:declaration` `:recognized`
* category `:source-location` kind `:declaration`
* category `:setf` kind `:expander`
* category `:typed-structure` `:info`
* category `:random-documentation` `:stuff`
* category `:type` `:compiler-layout` `:deprecated` `:expander` 
* category `:prin1`
* category `:no-ir2-yet`
* category `:test`
* category `:rest-p`
* category `:ref-trans`

## `fun-info`

Infodb slots specified by `:function :info` contains a `SB-C::FUN-INFO` structure.
Most internal / standard functions have its fun-info, which stores information on several optimization methods.

The macros most commonly used to add entry to this fun-info are `sb-c:defknown`, `sb-c:defoptimizer`, `sb-c:deftransform`.

## `defknown`



## compilation call stack

Compilation runs as follows:

* 

## 