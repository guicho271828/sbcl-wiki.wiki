Still lots of speculations here. Also, I only talk about 64 bit systems.

## Overview

Lisp objects have tag bits for denoting its own type, otherwise you do not know what kind of object a particular 64bit region has.
(the same 64bit data in a particular address may be an integer, a pointer or a double-float.)

Fixnums, for example, can hold only 62 bits on x64, thus `most-positive-fixnum` is 2^62-1 (1 bit for the sign).

Floats should generally be treated as a boxed object when it is passed across function boundaries.
This is because e.g. double-float needs full 64 bits to maintain the accuracy, and there is no space to hold the tags.
There are many exceptions to this, though: This excludes `labels`,`flet`, inlined functions, or some deftransformed functions.
Functions declared to return a specific subtype of float also seems to be able to return immediate floats (the caller may box it, though).

The tag usually consumes 3 bits, with exception of fixnums where 1 bit of data is intruding into the tag.
This tag is called the lowtag because it uses the lower bits of a word.

Widetags are for some types that require much more information, such as arrays.

```lisp
;;; the heap types, stored in 8 bits of the header of an object on the
;;; heap, to identify the type of the heap object (which'll be at
;;; least two machine words, often more)
```

As written above, also confirmed by the test using `(room)` and `(gc)`, each object requires at least two words (16bytes, 128bits).

SBCL does not optimize the object size using the slot types. It follows a seemingly weird rule (I believe this has something to do with tags), but it is not packing multiple slots into a single word as you can do in C. BTW, [The Lost Art of C Structure Packing](http://www.catb.org/esr/structure-packing/) is an interesting read...

```
(defstruct ub4s-0)                                                               ; 16 bytes, 2 words
(defstruct ub4s-1 (s1 0 :type (unsigned-byte 4)))                                ; 32 bytes, 4 words
(defstruct ub4s-2 (s1 0 :type (unsigned-byte 4)) (s2 0 :type (unsigned-byte 4))) ; 32 bytes, 4 words
(defstruct ub4s-3 (s1 0 :type (unsigned-byte 4)) .. (s3 0 :type (unsigned-byte 4))) ; 48 bytes, 6 words
(defstruct ub4s-4 (s1 0 :type (unsigned-byte 4)) .. (s4 0 :type (unsigned-byte 4))) ; 48 bytes, 6 words
```

I used to think that widetags are stored in the unused 16 bits of a pointer, but it does not seem the case.
For a context, x86_64 systems only uses 48 bit address space because there are no such physical memory hardware that requires 64 bits anyways. So the remaining 16 bits can store anything.

## lowtags

In `early-objdef.lisp`.

    even-fixnum-lowtag
    other-immediate-0-lowtag
    pad0-lowtag
    instance-pointer-lowtag
    pad1-lowtag
    other-immediate-1-lowtag
    pad2-lowtag
    list-pointer-lowtag
    odd-fixnum-lowtag
    other-immediate-2-lowtag
    pad3-lowtag
    fun-pointer-lowtag
    pad4-lowtag
    other-immediate-3-lowtag
    pad5-lowtag
    other-pointer-lowtag

## widetags

In `early-objdef.lisp`:

```lisp
bignum-widetag                            ;  0A   11  0A   11
ratio-widetag                             ;  0E   15  0E   15
single-float-widetag                      ;  12   19  12   19
double-float-widetag                      ;  16   1D  16   1D
complex-widetag                           ;  1A   21  1A   21
complex-single-float-widetag              ;  1E   25  1E   25
complex-double-float-widetag              ;  22   29  22   29

code-header-widetag                       ;  26   2D  26   2D

simple-fun-widetag                        ;  2A   31  2A   31
closure-widetag                           ;  2E   35  2E   35
funcallable-instance-widetag              ;  32   39  32   39

;; x86[-64] does not have objects with this widetag,
#!+(or x86 x86-64) unused00-widetag
#!-(or x86 x86-64)
return-pc-widetag                         ;  36   3D  36   3D

value-cell-widetag                        ;  3A   41  3A   41
symbol-widetag                            ;  3E   45  3E   45
character-widetag                         ;  42   49  42   49
sap-widetag                               ;  46   4D  46   4D
unbound-marker-widetag                    ;  4A   51  4A   51
weak-pointer-widetag                      ;  4E   55  4E   55
instance-widetag                          ;  52   59  52   59
fdefn-widetag                             ;  56   5D  56   5D

no-tls-value-marker-widetag               ;  5A   61  5A   61
#!-sb-simd-pack
unused01-widetag                          ;  5E       5E
#!+sb-simd-pack
simd-pack-widetag                         ;       65       65
filler-widetag                            ;  62   69  62   69
unused03-widetag                          ;  66   6D  66   6D
unused04-widetag                          ;  6A   71  6A   71
unused05-widetag                          ;  6E   75  6E   75
unused06-widetag                          ;  72   79  72   79
unused07-widetag                          ;  76   7D  76   7D
#!-64-bit
unused08-widetag                          ;  7A       7A
#!-64-bit
unused09-widetag                          ;  7E       7E

simple-array-widetag                      ;  82   81  82   81
simple-array-unsigned-byte-2-widetag      ;  86   85  86   85
simple-array-unsigned-byte-4-widetag      ;  8A   89  8A   89
simple-array-unsigned-byte-7-widetag      ;  8E   8D  8E   8D
simple-array-unsigned-byte-8-widetag      ;  92   91  92   91
simple-array-unsigned-byte-15-widetag     ;  96   95  96   95
simple-array-unsigned-byte-16-widetag     ;  9A   99  9A   99

#!-64-bit
simple-array-unsigned-fixnum-widetag      ;  9E   A5  9E   A5
simple-array-unsigned-byte-31-widetag     ;  A2   9D  A2   9D
simple-array-unsigned-byte-32-widetag     ;  A6   A1  A6   A1
#!+64-bit
simple-array-unsigned-fixnum-widetag      ;  9E   A5  9E   A5
#!+64-bit
simple-array-unsigned-byte-63-widetag     ;       A9       A9
#!+64-bit
simple-array-unsigned-byte-64-widetag     ;       AD       AD
simple-array-signed-byte-8-widetag        ;  AA   B1  AA   B1
simple-array-signed-byte-16-widetag       ;  AE   B5  AE   B5
#!-64-bit
simple-array-fixnum-widetag               ;  B2   BD  B2   BD
simple-array-signed-byte-32-widetag       ;  B6   B9  B6   B9
#!+64-bit
simple-array-fixnum-widetag               ;  B2   BD  B2   BD
#!+64-bit
simple-array-signed-byte-64-widetag       ;       C1       C1
simple-array-single-float-widetag         ;  BA   C5  BA   C5
simple-array-double-float-widetag         ;  BE   C9  BE   C9
simple-array-complex-single-float-widetag ;  C2   CD  C2   CD
simple-array-complex-double-float-widetag ;  C6   D1  C6   D1
simple-bit-vector-widetag                 ;  CA   D5  CA   D5
simple-vector-widetag                     ;  CE   D9  CE   D9

;; Strings
simple-array-nil-widetag                  ;  D2   DD  D2   DD
simple-base-string-widetag                ;  D6   E1  D6   E1
#!+sb-unicode
simple-character-string-widetag           ;  DA   E5
#!+sb-unicode
complex-character-string-widetag          ;  DE   E9
complex-base-string-widetag               ;  E2   ED  DA   E5
complex-vector-nil-widetag                ;  E6   F1  DE   E9

complex-bit-vector-widetag                ;  EA   F5  E2   ED
complex-vector-widetag                    ;  EE   F9  E6   F1
complex-array-widetag                     ;  F2   FD  EA   F5
```

## SAET : Specialized Array Element Type

`simple-array-unsigned-byte-2` etc. are built-in classes for specialized array types.
They are specialized to pack elements as dense as possible, for example `simple-array-unsigned-byte-2`
consumes 2 bits for each index. Accessors are optimized for each SAET, including `replace`, `fill` etc.

For some SAETs whose element size is below the word size, such as simple-bit-array or `simple-array-unsigned-byte-2`, operations like `replace`, `fill` etc are performed word-wise. Bitvector operations like `bit-and` etc. are also performed word-wise.

There is a very convenient internal function `(%sb-kernel:vector-raw-bits array index)` with which you can load/store a particular 64bit word by a word offset.

SBCL has weird specialized types such as `simple-array-unsigned-byte-7` or `simple-array-nil`.
Its background is noted somewhere (I lost the link I obtained from #sbcl maintainers, sorry),
but it is directly related to the type upgrading rule in ANSI spec.

In a nutshell, type upgrading requires that, if you have two types that has a common supertype and implement specialized arrays for those two types, then you also have to implement specialized arrays for the **most common** supertype of the two types.
Now, if you implement SAETs for `(signed-byte 8)` and `(unsigned-byte 8)`, ANSI requires you to also implement SAET for `(unsigned-byte 7)` which is the most common supertype of both. Same weird things happen to `simple-array-nil` which can store nothing.
