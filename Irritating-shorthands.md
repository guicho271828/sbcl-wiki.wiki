Some abbreviations are noted in the [TLA file in the SBCL repository](https://github.com/sbcl/sbcl/blob/master/TLA). Others are not.


## Simple abbreviations

+ ARG :: argument
+ DX ::  dynamic-extent
+ FUN :: function
+ GC ::  garbage collect(ion)
+ N ::
  + new: number, as in e.g. N-PASSES or N-WORD-BITS
  + old: conventional prefix for temporary variables used to implement evaluate-only-once semantics in macros
+ NLE :: non-local entry
+ NLX :: non-local exit (in compiler IR2)
+ SB ::  storage base (in compiler IR2)
+ SC ::  storage class (in compiler IR2)
+ TN ::  temporary name (?) (in compiler IR2)
+ VAR :: variable (in the lisp entity "noun" sense, not in the adjectival sense)
+ XEP :: external entry point
+ SAET :: Specialized Array Element Type
+ LTV :: load-time-value in common lisp
+ XC :: Cross Compilation
+ PCL :: Portable implementation of CLOS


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

There are also some aliases. Primitive types are defined by `!def-primitive-type-alias` macro (meta-vmdef.lisp) and stored in `SB-C::*BACKEND-PRIMITIVE-TYPE-ALIASES*` (backend.lisp) .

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

## LTN :  

From ltn.lisp : 

```lisp
;;;; This file contains the LTN pass in the compiler. LTN allocates
;;;; expression evaluation TNs, makes nearly all the implementation
;;;; policy decisions, and also does a few other miscellaneous things.
```

## GTN : 

From gtn.lisp:

```lisp
;;;; This file contains the GTN pass in the compiler. GTN allocates
;;;; the TNs that hold the values of lexical variables and determines
;;;; the calling conventions and passing locations used in function
;;;; calls.
```

## SB : storage base

```lisp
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
```

The actual meta-data of storage bases are stored in `SB-C:*BACKEND-SBS*` in `backend.lisp`.

```lisp
*BACKEND-SBS* names a global variable:
  Declared type: SIMPLE-VECTOR
  Declared always-bound.
  Value: #(#S(FINITE-SB-TEMPLATE
              :NAME SB-VM::REGISTERS
              :KIND :FINITE
              :SIZE 32
              :INDEX 0
              :SIZE-INCREMENT 32
              :SIZE-ALIGNMENT 1)
           #S(FINITE-SB-TEMPLATE
              :NAME SB-VM::FLOAT-REGISTERS
              :KIND :FINITE
              :SIZE 16
              :INDEX 1
              :SIZE-INCREMENT 16
              :SIZE-ALIGNMENT 1)
           #S(FINITE-SB-TEMPLATE
              :NAME SB-VM::STACK
              :KIND :UNBOUNDED
              :SIZE 2
              :INDEX 2
              :SIZE-INCREMENT 1
              :SIZE-ALIGNMENT 1)
           #S(STORAGE-BASE :NAME CONSTANT :KIND :NON-PACKED :SIZE 0)
           #S(STORAGE-BASE
              :NAME SB-VM::IMMEDIATE-CONSTANT
              :KIND :NON-PACKED
              :SIZE 0)
           #S(FINITE-SB-TEMPLATE
              :NAME SB-VM::NOISE
              :KIND :UNBOUNDED
              :SIZE 2
              :INDEX 3
              :SIZE-INCREMENT 2
              :SIZE-ALIGNMENT 1))
```

## SC : storage class


```lisp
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

The actual meta-data of storage bases are stored in `SB-C:*BACKEND-SCS*` in `backend.lisp`.

```lisp
(alexandria:hash-table-alist SB-C:*BACKEND-SC-NAMES*)
=>
((SB-C:UNWIND-BLOCK . #<SB-C:SC :NAME SB-C:UNWIND-BLOCK>)
 (SB-C:CATCH-BLOCK . #<SB-C:SC :NAME SB-C:CATCH-BLOCK>)
 (SB-VM::SINGLE-SSE-REG . #<SB-C:SC :NAME SB-VM::SINGLE-SSE-REG>)
 (SB-VM::DOUBLE-SSE-REG . #<SB-C:SC :NAME SB-VM::DOUBLE-SSE-REG>)
 (SB-VM::INT-SSE-REG . #<SB-C:SC :NAME SB-VM::INT-SSE-REG>)
 (SB-VM::SSE-REG . #<SB-C:SC :NAME SB-VM::SSE-REG>)
 (SB-VM::COMPLEX-DOUBLE-REG . #<SB-C:SC :NAME SB-VM::COMPLEX-DOUBLE-REG>)
 (SB-VM::COMPLEX-SINGLE-REG . #<SB-C:SC :NAME SB-VM::COMPLEX-SINGLE-REG>)
 (SB-VM::DOUBLE-REG . #<SB-C:SC :NAME SB-VM::DOUBLE-REG>)
 (SB-VM::SINGLE-REG . #<SB-C:SC :NAME SB-VM::SINGLE-REG>)
 (SB-VM::BYTE-REG . #<SB-C:SC :NAME SB-VM::BYTE-REG>)
 (SB-VM::DWORD-REG . #<SB-C:SC :NAME SB-VM::DWORD-REG>)
 (SB-VM::WORD-REG . #<SB-C:SC :NAME SB-VM::WORD-REG>)
 (SB-VM::UNSIGNED-REG . #<SB-C:SC :NAME SB-VM::UNSIGNED-REG>)
 (SB-VM::SIGNED-REG . #<SB-C:SC :NAME SB-VM::SIGNED-REG>)
 (SB-VM::SAP-REG . #<SB-C:SC :NAME SB-VM::SAP-REG>)
 (SB-VM::CHARACTER-REG . #<SB-C:SC :NAME SB-VM::CHARACTER-REG>)
 (SB-VM::DESCRIPTOR-REG . #<SB-C:SC :NAME SB-VM::DESCRIPTOR-REG>)
 (SB-VM::ANY-REG . #<SB-C:SC :NAME SB-VM::ANY-REG>)
 (SB-VM::IGNORE-ME . #<SB-C:SC :NAME SB-VM::IGNORE-ME>)
 (SB-VM::SINGLE-SSE-STACK . #<SB-C:SC :NAME SB-VM::SINGLE-SSE-STACK>)
 (SB-VM::DOUBLE-SSE-STACK . #<SB-C:SC :NAME SB-VM::DOUBLE-SSE-STACK>)
 (SB-VM::INT-SSE-STACK . #<SB-C:SC :NAME SB-VM::INT-SSE-STACK>)
 (SB-VM::COMPLEX-DOUBLE-STACK . #<SB-C:SC :NAME SB-VM::COMPLEX-DOUBLE-STACK>)
 (SB-VM::COMPLEX-SINGLE-STACK . #<SB-C:SC :NAME SB-VM::COMPLEX-SINGLE-STACK>)
 (SB-VM::DOUBLE-STACK . #<SB-C:SC :NAME SB-VM::DOUBLE-STACK>)
 (SB-VM::SINGLE-STACK . #<SB-C:SC :NAME SB-VM::SINGLE-STACK>)
 (SB-VM::SAP-STACK . #<SB-C:SC :NAME SB-VM::SAP-STACK>)
 (SB-VM::CHARACTER-STACK . #<SB-C:SC :NAME SB-VM::CHARACTER-STACK>)
 (SB-VM::UNSIGNED-STACK . #<SB-C:SC :NAME SB-VM::UNSIGNED-STACK>)
 (SB-VM::SIGNED-STACK . #<SB-C:SC :NAME SB-VM::SIGNED-STACK>)
 (SB-VM::CONTROL-STACK . #<SB-C:SC :NAME SB-VM::CONTROL-STACK>)
 (SB-VM::IMMEDIATE . #<SB-C:SC :NAME SB-VM::IMMEDIATE>)
 (SB-VM::SINGLE-SSE-IMMEDIATE . #<SB-C:SC :NAME SB-VM::SINGLE-SSE-IMMEDIATE>)
 (SB-VM::DOUBLE-SSE-IMMEDIATE . #<SB-C:SC :NAME SB-VM::DOUBLE-SSE-IMMEDIATE>)
 (SB-VM::INT-SSE-IMMEDIATE . #<SB-C:SC :NAME SB-VM::INT-SSE-IMMEDIATE>)
 (SB-VM::FP-COMPLEX-DOUBLE-IMMEDIATE . #<SB-C:SC :NAME SB-VM::FP-COMPLEX-DOUBLE-IMMEDIATE>)
 (SB-VM::FP-COMPLEX-SINGLE-IMMEDIATE . #<SB-C:SC :NAME SB-VM::FP-COMPLEX-SINGLE-IMMEDIATE>)
 (SB-VM::FP-DOUBLE-IMMEDIATE . #<SB-C:SC :NAME SB-VM::FP-DOUBLE-IMMEDIATE>)
 (SB-VM::FP-SINGLE-IMMEDIATE . #<SB-C:SC :NAME SB-VM::FP-SINGLE-IMMEDIATE>)
 (SB-VM::FP-COMPLEX-DOUBLE-ZERO . #<SB-C:SC :NAME SB-VM::FP-COMPLEX-DOUBLE-ZERO>)
 (SB-VM::FP-COMPLEX-SINGLE-ZERO . #<SB-C:SC :NAME SB-VM::FP-COMPLEX-SINGLE-ZERO>)
 (SB-VM::FP-DOUBLE-ZERO . #<SB-C:SC :NAME SB-VM::FP-DOUBLE-ZERO>)
 (SB-VM::FP-SINGLE-ZERO . #<SB-C:SC :NAME SB-VM::FP-SINGLE-ZERO>)
 (SB-KERNEL:CONSTANT . #<SB-C:SC :NAME SB-KERNEL:CONSTANT>))
```