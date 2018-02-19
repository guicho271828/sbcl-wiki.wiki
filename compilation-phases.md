## Reading strings/files and invoking the compiler

Needless to say, sbcl is an ANSI compliant common lisp. So the first part of the compiler is `read`-ing and `compile`ing the source code, or `compile-file` source code (which is almost equivalent).

sbcl's `compile-file` has `:block-compile` keyword option inherited from cmucl. Block compilation is a method that inlines functions within a certain range of the code surrounded by `(declaim (start-block name)) ... (declaim (end-block api))`. This is currently disabled, the reason is discussed [here](https://sourceforge.net/p/sbcl/mailman/message/3493226/). Without inlining, it forces passing/returning float values only in the boxed (tagged) representation which is slow. There are several ways to achieve the same functionality: inlining or using `labels`.

`compile-file` has other options, see the [[original documentation|compile-file]].

## macro expansion

* macroexpand [ANSI]
* macroexpand-1 [ANSI]
* compiler-macroexpand [ANSI]

Note that macroexpansion is intertwined with other compiler internals, such as `ir1-transform`. This observation follows from the fact that the `&environment` variable recognizes the variables types, including the inferred ones.

## `sb-int:info` structure

all compiler information is stored in a so-called `info` database.
The API for accessing this database is `(sb-int:info category kind name)` e.g. `(sb-int:info :function :info 'make-list)`.

In the source code I saw following combinations. They are not well documented:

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

The macros to manipulate (mostly only adding) fun-info are `sb-c:defknown`, `sb-c:defoptimizer`, `sb-c:deftransform`.

## `sb-c:defknown`

`defknown` sets up a `fun-info` entry in the infodb. Thus it should be called before other macros are evaluated.
Re-evaluating this macro inserts a new `fun-info` instance, which is equivalent to wiping the infodb for that function.

It provides the following information:

* function attributes, such as `movable`, `flushable`, `dx-safe`. This is discussed in [[function attributes]].
* function types. This is a static one, similar to the `ftype`'d information. What you see from `declared type` also comes from this.

Original documentation [[here|defknown]].

## `sb-c:deftransform`

`deftransform` can be seen as an implementation-specific, internal version of `define-compiler-macro` dispatched by the inferred argument types. For example, if the type of an argument of a call to `copy-seq` is known to be a `vector` in compile time, and if there is a `deftransform` specialized with `vector` with a loop-based, specialized version of the function, then the call can be replaced with the transformation result.

**implementation**: Roughly, the transformer function is similar to a macro expansion function. These functions are stored in the `transforms` slot in `fun-info`.

Original documentation [[here|deftransform]].

## `sb-c:defoptimizer`

Original documentation [[here|defoptimizer]].

Used to implement methods for deriving other types of information. Syntax is `(defoptimizer name ...)` or `(defoptimzer (name kind) ...)`. However, the first type of `defoptimizer` without `kind` is rare, only used in `vm-ir2tran.lisp`. It looks like they are some kind of hack to implement functions that happened to have the same function signatures. So, let's focus on the second type of `defoptimizer`.

Documentation says `kind` is one of `DERIVE-TYPE`, `OPTIMIZER`, `LTN-ANNOTATE` and `IR2-CONVERT`. This is not true, there is no such restriction. There is no real documentation for each `kind`. However, the result of these optimization functions are stored in the corresponding slot with the same name in `fun-info`. See [[fun-info documentation|fun-info]].

Following `kinds` are actually used.

* `derive-type`

the optimizer function defined by `derive-type` is used to derive the return-type of a function call from the types of arguments.
For example, the result type of `(random arg)` is equivalent to the type of `arg`, and this can be implemented by `derive-type`.
It should be a function that returns ~~a type specifier~~ a `CTYPE` object. `CTYPE` object can be constructed from a type specifier using `sb-kernel:specifier-type`.

* `stack-allocate-result`

Returns a boolean, allows stack allocation if true.

* `optimizer`

It allows misc optimizations, modifying the LVARs.
Returns true if further optimizations of the call shouldn't be attempted.

Example: converting `(values-list (list x y z))` into `(values x y z)`.
Example: constant folding `coerce`.

* `ltn-annotate` : I have no idea what `LTN` means. SBCL contains lots of these unreadable abbreviations and it sucks.
* `ir2-convert` provides special ir2 conversion for irregular functions.
* `ir2-hook`
* `constraint-propagate-if` : Used only once in `compiler/typetran.lisp:(defoptimizer (%typep-wrapper constraint-propagate-if)`.

## `define-source-transform`

This is essentially the same as compiler macros. It does not investigate the arguments and unconditionally expands a function call into another form. Expander functions are stored in `(info :function :source-transform)`.
I do not know why this mechanism still exists. It should be removed I guess.
Original documentation [[here|define-source-transform]].

## `def-ir1-translator`

Used to implement a special form. Stores information in `(info :function :ir1-convert)`. Original documentation [[here|def-ir1-translator]].

## LVARs
## Combination
## flow-based constraint propagation details
## IR2
## object representation
### tags
### widetag
### arrays, saet
specialized array element type
### structures
## VOPs
## SCS
## calling conventions

## summary of compilation call stack

target-main.lisp/

```
common-lisp:compile
sb-c:compile-in-lexenv
sb-c::actually-compile
```
main.lisp/

```lisp
sb-c::%compile
sb-c::make-functional-from-toplevel-lambda --- returns a COMPONENT from a lambda expression
  sb-c::ir1-convert-lambda
    binds *current-component* here to an empty component
    sb-c::make-lambda-vars
    sb-c::process-decls
    sb-c::ir1-convert-hairy-lambda
    or sb-c::ir1-convert-lambda-body --- these things push blocks into *current-component*

sb-c::locall-analyze-clambdas-until-done *current-component*
sb-c::compile-component *current-component*
sb-c::ir1-phases
loop until *reoptimize-after-type-check-max*
  sb-c::ir1-optimize-until-done
  loop until *max-optimize-iterations*
    sb-c::ir1-optimize component
    loop for each block in the component:
      sb-c::ir1-optimize-block block
      loop for node in the block:
        dispatch for each node type:
          ref            -> nil
          combination    -> ir1-optimize-combination
          cif            -> ir1-optimize-if
          creturn        -> ir1-optimize-return
          mv-combination -> ir1-optimize-mv-combination
          exit           -> ??
          set            -> ir1-optimize-set
          cast           -> ir1-optimize-cast

eliminate-dead-code
dfo-as-needed         -- what the heck is DFO
%compile-component    -- IR2
  gtn-analyze         -- what the heck is GTN, TN, LTN
  ltn-analyze
  dfo-as-needed
  control-analyze
  stack-analyze
  dfo-as-needed
  ir2-convert
  ir2-optimize
  delete-unreferenced-tns
  lifetime-analyze
  delete-no-op-vops
  ir2-optimize-jumps
  optimize-constant-loads
  generate-code
  fasl-dump-component or make-core-component
  (setf (component-info component) :dead) --- otherwise the component is :live
```

## So, what are components, blocks and nodes?

    SB-C::CBLOCK:   optimization is done on block-based
    SB-C:COMPONENT: single component has multiple blocks cf. (do-blocks (component) &body body)
                    each component has REOPTIMIZE flag

curious slots in sb-c:component
+ lambdas
+ new-functionals
+ outer-loop

## ir1 control special variables affecting performance:

+ `*loop-analyze*` bool --- loop analysis for register allocation. default T
+ `*max-optimize-iterations*` integer, default 
+ `*reoptimize-after-type-check-max*` integer, default 10

## tracing the compiler

```
(compile nil '(lambda (a b) (+ a b)))
  0: (COMPILE NIL (LAMBDA (A B) (+ A B)))
    1: (SB-C:COMPILE-IN-LEXENV (LAMBDA (A B) (+ A B)) #<NULL-LEXENV> NIL)
      2: (SB-C::ACTUALLY-COMPILE NIL (LAMBDA (A B) (+ A B)) #<NULL-LEXENV> NIL NIL NIL)
        3: (SB-C::%COMPILE (LAMBDA (A B) (+ A B)) #<SB-C::CORE-OBJECT {100F8BB5A3}> :NAME NIL :PATH
                           (SB-C::ORIGINAL-SOURCE-START 0 0))
          4: (SB-C::COMPILE-COMPONENT #<SB-C:COMPONENT :NAME (LAMBDA (A B)) {100F8C2543}>)
          4: SB-C::COMPILE-COMPONENT returned
        3: SB-C::%COMPILE returned #<FUNCTION (LAMBDA (A B)) {100C0F25DB}>
      2: SB-C::ACTUALLY-COMPILE returned #<FUNCTION (LAMBDA (A B)) {100C0F25DB}> NIL NIL
    1: SB-C:COMPILE-IN-LEXENV returned #<FUNCTION (LAMBDA (A B)) {100C0F25DB}> NIL NIL
  0: COMPILE returned #<FUNCTION (LAMBDA (A B)) {100C0F25DB}> NIL NIL
```

# Irritating shorthands

```lisp
AVER: like CL:ASSERT and CL:CHECK-TYPE, but lighter-weight
SB: storage base
SC: storage class

;;; A Storage Base represents a physical storage resource such as a
;;; register set or stack frame. Storage bases for non-global
;;; resources such as the stack are relativized by the environment
;;; that the TN is allocated in. Packing conflict information is kept
;;; in the storage base, but non-packed storage resources such as
;;; closure environments also have storage bases.
;;;
;;; Some storage bases:
;;;     General purpose registers
;;;     Floating point registers
;;;     Boxed (control) stack environment
;;;     Unboxed (number) stack environment
;;;     Closure environment
;;;
;;; A storage class is a potentially arbitrary set of the elements in
;;; a storage base. Although conceptually there may be a hierarchy of
;;; storage classes such as "all registers", "boxed registers", "boxed
;;; scratch registers", this doesn't exist at the implementation
;;; level. Such things can be done by specifying storage classes whose
;;; locations overlap. A TN shouldn't have lots of overlapping SC's as
;;; legal SC's, since time would be wasted repeatedly attempting to
;;; pack in the same locations.

;;; Some SCs:
;;;     Reg: any register (immediate objects)
;;;     Save-Reg: a boxed register near r15 (registers easily saved in a call)
;;;     Boxed-Reg: any boxed register (any boxed object)
;;;     Unboxed-Reg: any unboxed register (any unboxed object)
;;;     Float-Reg, Double-Float-Reg: float in FP register.
;;;     Stack: boxed object on the stack (on control stack)
;;;     Word: any 32bit unboxed object on nstack.
;;;     Double: any 64bit unboxed object on nstack.
```
