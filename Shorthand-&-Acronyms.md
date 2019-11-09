Some abbreviations are noted in the [TLA file in the SBCL repository](https://github.com/sbcl/sbcl/blob/master/TLA). Others are not.


## Simple abbreviations

+ ARG : argument
+ DFO : Depth First Order
+ DX :  dynamic-extent
+ EA : effective address (structure)
+ FOP: fasl operation
+ FNDB: the compiler’s database (function database?)
+ FUN : function
+ GC :  garbage collect(ion)
+ LTV : load-time-value in common lisp
+ LVAR : Linear Variable
+ MLF : ? (LF is probably 'Load Form', maybe M = method)
+ N 
  + new convension : number, as in e.g. N-PASSES or N-WORD-BITS
  + old convension : conventional prefix for temporary variables used to implement evaluate-only-once semantics in macros
+ NLE : non-local entry
+ NLX : non-local exit (in compiler IR2)
+ PCL : Portable implementation of CLOS
+ SAET : Specialized Array Element Type
+ SB :  storage base (in compiler IR2)
+ SC :  storage class (in compiler IR2)
+ SCS : storage classes - will likely be a list of SCs (in compiler IR2)
+ TN :  temporary name (in compiler IR2)
+ TNS: temporary names - will likely be a list of TNs (in compiler IR2)
+ TRAMP: trampoline
+ VAR : variable (in the lisp entity "noun" sense, not in the adjectival sense)
+ XC : Cross Compilation
+ XEP : external entry point

## AVER

`SB-INT:AVER` is a macro like CL:ASSERT and CL:CHECK-TYPE, but "lighter-weight". However, it is "lighter" only in terms of code size.
Macroexpansion of `cl:assert` can be huge because it has to establish a restart, while AVER hides this in a function call to `%failed-aver`.

Note for non-native speakers: verb `aver` means to *declare something positively*. https://www.merriam-webster.com/dictionary/aver

```
Definition of aver 
averred; averring
transitive verb
1 : to declare positively

    Mr. Murray avers that many large organizations in the private sector are run by curmudgeons like him … —Joseph Epstein 

2 law
a : to verify or prove to be true in pleading a cause
b : to allege or assert in pleading
```

## PType : PRIMITIVE-TYPEs

```lisp
;;; A PRIMITIVE-TYPE is used to represent the aspects of type
;;; interesting to the VM. Selection of IR2 translation templates is
;;; done on the basis of the primitive types of the operands, and the
;;; primitive type of a value is used to constrain the possible
;;; representations of that value.
```

VOPs do not thus use common lisp types.
Primitive types are defined by `!def-primitive-type` macro (meta-vmdef.lisp) and stored in `SB-C::*BACKEND-PRIMITIVE-TYPE-NAMES*`.

Available PTypes:

```
(map nil #'print (alexandria:hash-table-keys SB-C::*BACKEND-PRIMITIVE-TYPE-NAMES*))
=>
SB-C:UNWIND-BLOCK 
SB-C:CATCH-BLOCK 
WEAK-POINTER 
SYSTEM-AREA-POINTER 
SIMPLE-VECTOR 
SB-VM::SIMPLE-ARRAY-COMPLEX-DOUBLE-FLOAT 
SB-VM::SIMPLE-ARRAY-COMPLEX-SINGLE-FLOAT 
SB-VM::SIMPLE-ARRAY-SIGNED-BYTE-64 
SB-VM::SIMPLE-ARRAY-FIXNUM 
SB-VM::SIMPLE-ARRAY-SIGNED-BYTE-32 
SB-VM::SIMPLE-ARRAY-SIGNED-BYTE-16 
SB-VM::SIMPLE-ARRAY-SIGNED-BYTE-8 
SB-VM::SIMPLE-ARRAY-UNSIGNED-BYTE-64 
SB-VM::SIMPLE-ARRAY-UNSIGNED-BYTE-63 
SB-VM::SIMPLE-ARRAY-UNSIGNED-FIXNUM 
SB-VM::SIMPLE-ARRAY-UNSIGNED-BYTE-32 
SB-VM::SIMPLE-ARRAY-UNSIGNED-BYTE-31 
SB-VM::SIMPLE-ARRAY-UNSIGNED-BYTE-16 
SB-VM::SIMPLE-ARRAY-UNSIGNED-BYTE-15 
SB-VM::SIMPLE-ARRAY-UNSIGNED-BYTE-8 
SB-VM::SIMPLE-ARRAY-UNSIGNED-BYTE-7 
SB-VM::SIMPLE-ARRAY-UNSIGNED-BYTE-4 
SB-VM::SIMPLE-ARRAY-UNSIGNED-BYTE-2 
SIMPLE-BIT-VECTOR 
SB-VM::SIMPLE-ARRAY-DOUBLE-FLOAT 
SB-VM::SIMPLE-ARRAY-SINGLE-FLOAT 
SB-KERNEL:SIMPLE-CHARACTER-STRING 
SIMPLE-BASE-STRING 
SB-VM::SIMPLE-ARRAY-NIL 
SB-KERNEL:SIMD-PACK-INT 
SB-KERNEL:SIMD-PACK-DOUBLE 
SB-KERNEL:SIMD-PACK-SINGLE 
SB-KERNEL:COMPLEX-DOUBLE-FLOAT 
SB-KERNEL:COMPLEX-SINGLE-FLOAT 
DOUBLE-FLOAT 
SINGLE-FLOAT 
COMPLEX 
RATIO 
BIGNUM 
SB-KERNEL:FUNCALLABLE-INSTANCE 
SB-KERNEL:INSTANCE 
LIST 
FUNCTION 
CHARACTER 
SB-VM::SIGNED-BYTE-64 
FIXNUM 
SB-VM::UNSIGNED-BYTE-64 
SB-VM::UNSIGNED-BYTE-63 
SB-VM::POSITIVE-FIXNUM 
T 
```


Objects of a certain primitive type can be stored only in the particular SCs specified in `!def-primitive-type`.
Corresponding CSs: (`generic/primtype.lisp`)

|Ptype                      |SC                                        |
|:-------------------------:|:----------------------------------------:|
|t                          |(descriptor-reg)                          |
|positive-fixnum            |(any-reg signed-reg unsigned-reg)         |
|unsigned-byte-31           |(signed-reg unsigned-reg descriptor-reg)  |
|unsigned-byte-32           |(unsigned-reg descriptor-reg)             |
|unsigned-byte-63           |(signed-reg unsigned-reg descriptor-reg)  |
|unsigned-byte-64           |(unsigned-reg descriptor-reg)             |
|fixnum                     |(any-reg signed-reg)                      |
|signed-byte-32             |(signed-reg descriptor-reg)               |
|signed-byte-64             |(signed-reg descriptor-reg)               |
|character                  |(character-reg any-reg)                   |
|function                   |(descriptor-reg)                          |
|list                       |(descriptor-reg)                          |
|instance                   |(descriptor-reg)                          |
|funcallable-instance       |(descriptor-reg)                          |
|bignum                     |(descriptor-reg)                          |
|ratio                      |(descriptor-reg)                          |
|complex                    |(descriptor-reg)                          |
|single-float               |(single-reg descriptor-reg)               |
|double-float               |(double-reg descriptor-reg)               |
|complex-single-float       |(complex-single-reg descriptor-reg)       |
|complex-double-float       |(complex-double-reg descriptor-reg)       |
|simd-pack-single           |(single-sse-reg descriptor-reg)           |
|simd-pack-double           |(double-sse-reg descriptor-reg)           |
|simd-pack-int              |(int-sse-reg descriptor-reg)              |
|system-area-pointer        |(sap-reg descriptor-reg)                  |
|weak-pointer               |(descriptor-reg)                          |
|catch-block                |(catch-block)                             |
|unwind-block               |(unwind-block)                            |
|all array primitive types  |(descriptor-reg)                          |

There are also some aliases. They are defined by `!def-primitive-type-alias` macro (meta-vmdef.lisp) and stored in `SB-C::*BACKEND-PRIMITIVE-TYPE-ALIASES*` (backend.lisp) .

```lisp
;;; This establishes a convenient handle on primitive type unions, or
;;; whatever. These names can only be used as the :ARG-TYPES or
;;; :RESULT-TYPES for VOPs and can map to anything else that can be
;;; used as :ARG-TYPES or :RESULT-TYPES (e.g. :OR, :CONSTANT).
```

+ `SIMD-PACK` : `(:OR SIMD-PACK-SINGLE SIMD-PACK-DOUBLE SIMD-PACK-INT)`
+ `UNTAGGED-NUM` : `(:OR FIXNUM POSITIVE-FIXNUM SIGNED-BYTE-64 UNSIGNED-BYTE-63 UNSIGNED-BYTE-64)`
+ `SIGNED-NUM` : `(:OR SIGNED-BYTE-64 FIXNUM UNSIGNED-BYTE-63 POSITIVE-FIXNUM)`
+ `UNSIGNED-NUM` : `(:OR UNSIGNED-BYTE-64 UNSIGNED-BYTE-63 POSITIVE-FIXNUM)`
+ `TAGGED-NUM` : `(:OR POSITIVE-FIXNUM FIXNUM)`


## SB : storage base
```lisp
;;; A Storage Base represents a physical storage resource such as a
;;; register set or stack frame. Storage bases for non-global
;;; resources such as the stack are relativized by the environment
;;; that the TN is allocated in. Packing conflict information is kept
;;; in the storage base, but non-packed storage resources such as
;;; closure environments also have storage bases.
```

Some storage bases:

     General purpose registers
     Floating point registers
     Boxed (control) stack environment
     Unboxed (number) stack environment
     Closure environmentA storage class is a potentially arbitrary set of the elements in

The actual meta-data of storage bases are stored in `SB-C:*BACKEND-SBS*` in `backend.lisp`. Its contents on x64 are:

```lisp
#S(FINITE-SB-TEMPLATE :NAME SB-VM::REGISTERS       :KIND :FINITE :SIZE 32 :INDEX 0 :SIZE-INCREMENT 32 :SIZE-ALIGNMENT 1)
#S(FINITE-SB-TEMPLATE :NAME SB-VM::FLOAT-REGISTERS :KIND :FINITE :SIZE 16 :INDEX 1 :SIZE-INCREMENT 16 :SIZE-ALIGNMENT 1)
#S(FINITE-SB-TEMPLATE :NAME SB-VM::STACK           :KIND :UNBOUNDED :SIZE 2 :INDEX 2 :SIZE-INCREMENT 1 :SIZE-ALIGNMENT 1)
#S(STORAGE-BASE :NAME CONSTANT :KIND :NON-PACKED :SIZE 0)
#S(STORAGE-BASE :NAME SB-VM::IMMEDIATE-CONSTANT :KIND :NON-PACKED :SIZE 0)
#S(FINITE-SB-TEMPLATE :NAME SB-VM::NOISE :KIND :UNBOUNDED :SIZE 2 :INDEX 3 :SIZE-INCREMENT 2 :SIZE-ALIGNMENT 1)
```

## SC : storage class

```lisp
;;; A storage class is a potentially arbitrary set of the elements in
;;; a storage base. Although conceptually there may be a hierarchy of
;;; storage classes such as "all registers", "boxed registers", "boxed
;;; scratch registers", this doesn't exist at the implementation
;;; level. Such things can be done by specifying storage classes whose
;;; locations overlap. A TN shouldn't have lots of overlapping SC's as
;;; legal SC's, since time would be wasted repeatedly attempting to
;;; pack in the same locations.
```

Some SCs:

    Reg: any register (immediate objects)
    Save-Reg: a boxed register near r15 (registers easily saved in a call)
    Boxed-Reg: any boxed register (any boxed object)
    Unboxed-Reg: any unboxed register (any unboxed object)
    Float-Reg, Double-Float-Reg: float in FP register.
    Stack: boxed object on the stack (on control stack)
    Word: any 32bit unboxed object on nstack.
    Double: any 64bit unboxed object on nstack.

A new CS is defined with `SB-C:DEFINE-STORAGE-CLASS` (meta-vmdef.lisp).
See [pkhuong's article](https://pvk.ca/Blog/Lisp/hacking_SSE_intrinsics-part_1.html) for example.
The actual meta-data of storage bases are stored in `SB-C:*BACKEND-SCS*` in `backend.lisp`.


```lisp
(map nil #'print (alexandria:hash-table-keys SB-C:*BACKEND-SC-NAMES*))
=>
SB-C:UNWIND-BLOCK 
SB-C:CATCH-BLOCK 
SB-VM::SINGLE-SSE-REG 
SB-VM::DOUBLE-SSE-REG 
SB-VM::INT-SSE-REG 
SB-VM::SSE-REG 
SB-VM::COMPLEX-DOUBLE-REG 
SB-VM::COMPLEX-SINGLE-REG 
SB-VM::DOUBLE-REG 
SB-VM::SINGLE-REG 
SB-VM::BYTE-REG 
SB-VM::DWORD-REG 
SB-VM::WORD-REG 
SB-VM::UNSIGNED-REG 
SB-VM::SIGNED-REG 
SB-VM::SAP-REG 
SB-VM::CHARACTER-REG 
SB-VM::DESCRIPTOR-REG 
SB-VM::ANY-REG 
SB-VM::IGNORE-ME 
SB-VM::SINGLE-SSE-STACK 
SB-VM::DOUBLE-SSE-STACK 
SB-VM::INT-SSE-STACK 
SB-VM::COMPLEX-DOUBLE-STACK 
SB-VM::COMPLEX-SINGLE-STACK 
SB-VM::DOUBLE-STACK 
SB-VM::SINGLE-STACK 
SB-VM::SAP-STACK 
SB-VM::CHARACTER-STACK 
SB-VM::UNSIGNED-STACK 
SB-VM::SIGNED-STACK 
SB-VM::CONTROL-STACK 
SB-VM::IMMEDIATE 
SB-VM::SINGLE-SSE-IMMEDIATE 
SB-VM::DOUBLE-SSE-IMMEDIATE 
SB-VM::INT-SSE-IMMEDIATE 
SB-VM::FP-COMPLEX-DOUBLE-IMMEDIATE 
SB-VM::FP-COMPLEX-SINGLE-IMMEDIATE 
SB-VM::FP-DOUBLE-IMMEDIATE 
SB-VM::FP-SINGLE-IMMEDIATE 
SB-VM::FP-COMPLEX-DOUBLE-ZERO 
SB-VM::FP-COMPLEX-SINGLE-ZERO 
SB-VM::FP-DOUBLE-ZERO 
SB-VM::FP-SINGLE-ZERO 
SB-KERNEL:CONSTANT 
```

## TN : Temporary Name

TNs are compiler-internal names that eventually get packed into registers or stack locations.

Be aware that most things aren't the thing itself but a pointer to the thing. So you don't put an array in a TN, but you do put the tagged lispobj/pointer to the array in a TN.

The assumption that TN stands for 'temporary name' is taken from ['The Python Compiler for CMU Common Lisp'](http://www.cs.cmu.edu/%7Eram/pub/lfp.ps)

## LTN : local TN ?

From ltn.lisp : 

```lisp
;;;; This file contains the LTN pass in the compiler. LTN allocates
;;;; expression evaluation TNs, makes nearly all the implementation
;;;; policy decisions, and also does a few other miscellaneous things.
```

ir2-block:
```
;; a vector that maps local TN numbers to TNs. Some entries may be
;; NIL, indicating that that number is unused. (This allows us to
;; delete local conflict information without compressing the LTN
;; numbers.)
;;
;; If an entry is :MORE, then this block contains only a single VOP.
;; This VOP has so many more arguments and/or results that they
;; cannot all be assigned distinct LTN numbers. In this case, we
;; assign all the more args one LTN number, and all the more results
;; another LTN number. We can do this, since more operands are
;; referenced simultaneously as far as conflict analysis is
;; concerned. Note that all these :MORE TNs will be global TNs.
(local-tns (make-array local-tn-limit) :type local-tn-vector)
```

## GTN : 

From gtn.lisp:

```lisp
;;;; This file contains the GTN pass in the compiler. GTN allocates
;;;; the TNs that hold the values of lexical variables and determines
;;;; the calling conventions and passing locations used in function
;;;; calls.
```

## DFO : Depth first order

dfo-as-needed calls find-dfo which:

    ;;; Find the DFO for a component, deleting any unreached blocks and
    ;;; merging any other components we reach. We repeatedly iterate over
    ;;; the entry points, since new ones may show up during the walk.

May be related to ['The Python Compiler for CMU Common Lisp'](http://www.cs.cmu.edu/%7Eram/pub/lfp.ps)s 'Find components'

## FOP

`fop-compilation` seems to be related to the bytecode-interpreter

Assuming that after seeing [this..](https://www.reddit.com/r/lisp/comments/btwt78/sbcl_153_released/epahg68?utm_source=share&utm_medium=web2x):
```
stassats

    What is done with, for example, a defvar if it is not compiled?

It's byte-code interpreted. Setting a variable (which is a single function call) doesn't really need to be compiled.
```
.. [https://github.com/sbcl/sbcl/commit/e7549c3ac1008eead29292a26b5a184200e0769d](this) and [https://github.com/sbcl/sbcl/commit/4a0dbc3f65cc48e3dcfddb5ff06dad80cdc0d2fb](this)
