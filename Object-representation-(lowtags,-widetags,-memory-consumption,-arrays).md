Every lisp object in SBCL consume double-words, which is 16 bytes (128 bits) on a 64bit architecture and 8 bytes (64bits) on a 32bit architecture.

To tell the type of a lisp object, one has to first look at its 4 least significant bits.
These bits are called a lowtag, a lightweight way to encode the type of the object.

The value of the lowtag is mapped to the type as defined in the `src/compiler/generic/early-objdef.lisp`:

    even-fixnum-lowtag       --- 0000
    other-immediate-0-lowtag --- 0001
    pad0-lowtag              --- 0010
    instance-pointer-lowtag  --- 0011
    pad1-lowtag              --- 0100
    other-immediate-1-lowtag --- 0101
    pad2-lowtag              --- 0110
    list-pointer-lowtag      --- 0111
    odd-fixnum-lowtag        --- 1000
    other-immediate-2-lowtag --- 1001
    pad3-lowtag              --- 1010
    fun-pointer-lowtag       --- 1011
    pad4-lowtag              --- 1100
    other-immediate-3-lowtag --- 1101
    pad5-lowtag              --- 1110
    other-pointer-lowtag     --- 1111

To decipher this a little bit, 

    fixnum                   --- *000
    other-immediate          --- **01
    
    instance-pointer-lowtag  --- 0011
    list-pointer-lowtag      --- 0111
    fun-pointer-lowtag       --- 1011
    other-pointer-lowtag     --- 1111

The remaining lowtags, marked as "pad", are not used.

The meaning of each lowtag is as follows:
+ fixnum           --- self-explanatory.
+ list-pointer     --- a pointer to a list (either a cons or a null)
+ fun-pointer      --- a pointer to a function.
+ other-pointer    --- a pointer to an object that is not a list nor a function.
+ instance-pointer --- used for representing CLOS objects (structure objects, standard objects etc.).
+ other-immediate  --- Objects that are not instances, such as cons, symbols, ratio, bignum, arrays. These objects consume 6 more bits for typing.

## widetags

The type of the objects that have other-immediate lowtags can be detected by looking at the 8 least significant bits called widetags.
Since widetags share the least significant bits with lowtags, all widetags finish with 0b01 on x86_64.
(this is different on 32bit, where other-immediate is 0b10.)

The remaining 56 bits (called headers) left of the first word can be used for arbitrary purposes.
Each object has one more word (since every object has 2 words) too.
For example, 32bit single-float can fit in this area.

```lisp
                                          ; +unicode -unicode
;;                           Word bits    ;  32 | 64  32 | 64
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

### structure

A structure is internally a simple vector. `SB-KERNEL:%INSTANCE-LENGTH` gives the the number of words used in this vector.

The "layout" of a structure-object is stored in a layout object, which is available from `sb-kernel::%instance-layout`. The layout contains a `bitmap` slot which is an integer (could be a bignum). Each bit in this integer represents whether the corresponding element in the vector is a normal lisp object or a "raw slot". "raw slots" can hold some immediate values without widetags and lowtags. For example, a slot with `single-float` type can be stored as a 32bit value instead of a usual double-word lisp object. The types available for "raw slots" are fixed and predefined in `!raw-slot-data-init`.

The layout also holds the length of the simple vector (returned by `layout-length`), but this can be different from the number of words returned by `%instance-length`.
`(%instance-ref instance i)` can return the i-th element of the vector (properly as a lisp value), while `(%raw-instance-ref/word instance index)` can return the i-th word of the vector as a 64 bit integer.

Therefore, SBCL tries to optimize the object size using the slot types, but not as much as done in C, where multiple slots can be packed into a single word. BTW, [The Lost Art of C Structure Packing](http://www.catb.org/esr/structure-packing/) is an interesting read...

```
(defstruct ub4s-0)                                                               ; 16 bytes, 2 words --- for the instance itself
(defstruct ub4s-1 (s1 0 :type (unsigned-byte 4)))                                ; 32 bytes, 4 words --- the first word of the first element of the vector (2 words) is used by s1, which has the "word" raw-slot.
(defstruct ub4s-2 (s1 0 :type (unsigned-byte 4)) (s2 0 :type (unsigned-byte 4))) ; 32 bytes, 4 words --- the second word of the first element of the vector (2 words) is used by s2.
(defstruct ub4s-3 (s1 0 :type (unsigned-byte 4)) .. (s3 0 :type (unsigned-byte 4))) ; 48 bytes, 6 words. layout-length returns 2.
(defstruct ub4s-4 (s1 0 :type (unsigned-byte 4)) .. (s4 0 :type (unsigned-byte 4))) ; 48 bytes, 6 words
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

## Complex Arrays and Array-headers : Other details on arrays

* Some arrays have array headers. An array header is an 8-byte object (defined in `compiler/generic/objdef.lisp`, viewable from `SB-VM:*PRIMITIVE-OBJECTS*`) that holds the information about the fill-pointers, dimensions, adjustability and displacement.
* An array header exists in a multi-dimensional array (including the simple ones) and non-simple arrays.
Non-simple arrays are arrays with either fill-pointers, adjustable, or displacement specified.
Arrays with array headers are called complex arrays throughout the SBCL source code.
**Note that this "complex" does not refer to the complex numbers.**
* Every access to the actual content of the array requires additional indirection through the array header in order to access the underlying "data vector" (described in the next section), thus slow.
* There are many deftransforms in `array-tran.lisp`. This file also contains deftransforms for specialized accessors such as `bit, sbit, char, schar`. These specialized accessors are just regular `aref` with some additional type checking.

* Complex bit-vectors, complex base strings, complex character strings have their own widetags separate from their simple counterparts, simple-bit-vector/base-string/character-string. Other complex arrays do not have their own widetags for the element types, but there is a distinction between complex-vector-widetag and complex-array-widetag.
* A convenient function `sb-kernel:array-underlying-widetag` can extract the widetag of the data array (see the next section) of the given array. This function avoids recursing through the array-headers for most specialized arrays by looking at the conversion table (`*specialized-array-element-type-properties*`) between the widetag for the complex specialized array and the widetag for the simple specialized array.

## data array : Other details on arrays

* The actual contents of an array `a` with a header is stored in a `simple-array` often called as `data-vector` or `data-array`.
This simple-array is accessible through a function `sb-kernel:%array-data`, which is compiled in a extremely complex way through `%def-reffer` in `fun-info-funs.lisp`. This is an example of `defoptimizer` without `kind` argument.
* When the size of multi-dimensional arrays are known at compile time, calls to `aref` seems to be compiled into `row-major-aref`, but the indirection through the header still exists. Address computation inside the data array of a multi-dimensional array is in the best case fully optimized into constants.
* Using %array-data is important when you truly want the performance. There are several use cases:
  * `(let ((data (%array-data a))) ...)` would suppress the indirection through array-header on each access, by keeping the address of data-array in a register, guaranteeing that the indirection is required only once. The downside of this is that you have to perform the index computation by yourself. However, this is not too difficult because `(array-dimension ...)` may be constant folded. See Example 4.
  * Treating a multidimensional array as a simple-array makes it easier to scan through the array, even more so if you use [sequence functions](http://www.lispworks.com/documentation/lw51/CLHS/Body/c_sequen.htm) like `replace`, `fill`, `count`, `find` etc. This also has a performance benefit, since bit-vectors and less-than-byte SAET'ed-arrays have specialized, word-wise iterated versions of these functions.
* Since a target array of a displaced array can further refer to another array, in order to obtain the data array you may have to call `%array-data` several times until `sb-kernel:array-header-p` returns nil.

* Similarly, there is an optimized accessor for each SAET such as `(optimized-vector-ref ...` 

* Internally, SBCL uses a lot of `with-array-data` macro that extracts the data array of a complex array, as well as computing the offset of the range.

## Layout of less-than-word SAET'ed multi-dimensional arrays

* For generic arrays and arrays whose SAET element size > 1 byte, the layout should be intuitive, and I believe SBCL is implementing it the sane way. See Example 1.
* However, it is not clear whether `(aref a 1 0)` is word/byte aligned for arrays with smaller SAET, such as `(simple-array (unsigned-byte 4) (2 17))`.  See Example 2.
  * Tl;dr; `(aref a 1 0)` is right after `(aref a 0 16)`, not word/byte aligned.

## Example 1 : layout of multi-dimensional arrays with FIXNUM

```lisp
(defun fn2 (a)
  (declare ((simple-array fixnum (5 5)) a))
  (print :a)
  (aref a 0 0))

; disassembly for FN2
; Size: 57 bytes. Origin: #x1005F1A9D5
; 9D5:       498B4C2460       MOV RCX, [R12+96]               ; no-arg-parsing entry point
                                                              ; thread.binding-stack-pointer
; 9DA:       48894DF8         MOV [RBP-8], RCX
; 9DE:       4883EC10         SUB RSP, 16
; 9E2:       BA6FD63A20       MOV EDX, #x203AD66F             ; :A
; 9E7:       B902000000       MOV ECX, 2
; 9EC:       48892C24         MOV [RSP], RBP
; 9F0:       488BEC           MOV RBP, RSP
; 9F3:       B858423620       MOV EAX, #x20364258             ; #<FDEFN PRINT>
; 9F8:       FFD0             CALL RAX
; 9FA:       488B75F0         MOV RSI, [RBP-16]   ; [RBP-16] is accessing the first argument. The second argument is in [RBP-24] and so on.
                                                  ; You can tell this from adding another argument before A.
                                                  ; Also cf. http://www.sbcl.org/sbcl-internals/Full-Calls.html
; 9FE:       488B4611         MOV RAX, [RSI+17]   ; I guessed this is for accessing the data-array of A,
                                                  ; but the offset for DATA slot for array primitive object is 4 (See Example 3),
                                                  ; which is not 32 = 4*8 bytes/word. I don't know why this is the case.
; A02:       488B5001         MOV RDX, [RAX+1]    ; This becomes [RAX+41] if (aref a 1 0) is used.
                                                  ; Since FIXNUM is 1 word, the offset is inlined (1 * 5 * 8 bytes/word = 40).
                                                  ; Additional 1 byte is presumably for skipping the LENGTH of VECTOR primitive type
                                                  ; (== simple-array.)
; A06:       488BE5           MOV RSP, RBP
; A09:       F8               CLC
; A0A:       5D               POP RBP
; A0B:       C3               RET
; A0C:       CC10             BREAK 16                        ; Invalid argument count trap
```

## Example 2 : layout of multi-dimensional arrays with less-than-word SAET

```lisp
(defun fn2 (a)
           (declare ((simple-array (unsigned-byte 4) (2 17)) a))
           (print (aref a 0 0))
           (print (aref a 0 1))
           (print (aref a 0 16))
           (print (aref a 1 0)))

disassembly for FN2
Size: 179 bytes. Origin: #x1005F1B442
42:       498B4C2460       MOV RCX, [R12+96]                ; no-arg-parsing entry point
                                                            ; thread.binding-stack-pointer
47:       48894DF8         MOV [RBP-8], RCX
4B:       488B45F0         MOV RAX, [RBP-16]       ; first argument.                                            
4F:       488B4011         MOV RAX, [RAX+17]       ; hmm...                                                     
53:       488B5001         MOV RDX, [RAX+1]        ; (aref a 0 0)                                               
57:       4883E20F         AND RDX, 15             ; must remove the higher 60 bits by 0x0004 (000....001111).
                                                   ; note that MOV loads 1 word (8 bytes, 64 bits = 16 x 4 bit cell).
5B:       48D1E2           SHL RDX, 1              ; converting (unsigned-byte 4) to a fixnum.
5E:       4883EC10         SUB RSP, 16
62:       B902000000       MOV ECX, 2
67:       48892C24         MOV [RSP], RBP
6B:       488BEC           MOV RBP, RSP
6E:       B858423620       MOV EAX, #x20364258              ; #<FDEFN PRINT>
73:       FFD0             CALL RAX
75:       488B45F0         MOV RAX, [RBP-16]
79:       488B4011         MOV RAX, [RAX+17]       ;                                                         
7D:       488B5001         MOV RDX, [RAX+1]        ; (aref a 0 1) is in the first byte of the array.
81:       48C1EA04         SHR RDX, 4              ; shifting 4 bits to the right, removing the lower 4 bits.
85:       4883E20F         AND RDX, 15             ; must remove the higher bits, again.
89:       48D1E2           SHL RDX, 1
8C:       4883EC10         SUB RSP, 16
90:       B902000000       MOV ECX, 2
95:       48892C24         MOV [RSP], RBP
99:       488BEC           MOV RBP, RSP
9C:       B858423620       MOV EAX, #x20364258              ; #<FDEFN PRINT>
A1:       FFD0             CALL RAX
A3:       488B45F0         MOV RAX, [RBP-16]
A7:       488B4011         MOV RAX, [RAX+17]       ; (aref a 0 0) .. (aref a 0 15) fits in the first 8 bytes.
AB:       488B5009         MOV RDX, [RAX+9]        ; (aref a 0 16). This is the first 4 bit of 9th byte.
AF:       4883E20F         AND RDX, 15             ; again, removing the higher bits.
B3:       48D1E2           SHL RDX, 1
B6:       4883EC10         SUB RSP, 16
BA:       B902000000       MOV ECX, 2
BF:       48892C24         MOV [RSP], RBP
C3:       488BEC           MOV RBP, RSP
C6:       B858423620       MOV EAX, #x20364258              ; #<FDEFN PRINT>
CB:       FFD0             CALL RAX
CD:       488B45F0         MOV RAX, [RBP-16]
D1:       488B4011         MOV RAX, [RAX+17]
D5:       488B5009         MOV RDX, [RAX+9]        ; (aref a 1 0). Whoa! not [RAX+10], but a combination of
D9:       48C1EA04         SHR RDX, 4              ; [RAX+9] + shift-by-4. This means that the smaller SAETs are
DD:       4883E20F         AND RDX, 15             ; packed and treated as a simple raw-major-array like
E1:       48D1E2           SHL RDX, 1              ; simple-array-unsigned-byte-4.
E4:       B902000000       MOV ECX, 2
E9:       FF7508           PUSH QWORD PTR [RBP+8]
EC:       B858423620       MOV EAX, #x20364258              ; #<FDEFN PRINT>
F1:       FFE0             JMP RAX
F3:       CC10             BREAK 16                         ; Invalid argument count trap

```


## Example 3 : content of `*primitive-objects*`
```lisp
;; If you look at *primitive-objects* , the element corresponding array says the offset for DATA is 4.
#S(PRIMITIVE-OBJECT
             :NAME ARRAY
             :WIDETAG T
             :LOWTAG OTHER-POINTER-LOWTAG
             :OPTIONS NIL
             :SLOTS (#S(PRIM-OBJECT-SLOT
                        :NAME FILL-POINTER
                        :REST-P NIL
                        :OFFSET 1
                        :OPTIONS (:TYPE INDEX :REF-TRANS
                                  %ARRAY-FILL-POINTER :REF-KNOWN
                                  #12=(FLUSHABLE FOLDABLE) :SET-TRANS
                                  (SETF %ARRAY-FILL-POINTER) :SET-KNOWN
                                  NIL)
                        :SPECIAL NIL)
                     #S(PRIM-OBJECT-SLOT
                        :NAME FILL-POINTER-P
                        :REST-P NIL
                        :OFFSET 2
                        :OPTIONS (:TYPE (MEMBER T NIL) :REF-TRANS
                                  %ARRAY-FILL-POINTER-P :REF-KNOWN #12#
                                  :SET-TRANS
                                  (SETF %ARRAY-FILL-POINTER-P)
                                  :SET-KNOWN NIL)
                        :SPECIAL NIL)
                     #S(PRIM-OBJECT-SLOT
                        :NAME ELEMENTS
                        :REST-P NIL
                        :OFFSET 3
                        :OPTIONS (:TYPE INDEX :REF-TRANS
                                  %ARRAY-AVAILABLE-ELEMENTS :REF-KNOWN
                                  #12# :SET-TRANS
                                  (SETF %ARRAY-AVAILABLE-ELEMENTS)
                                  :SET-KNOWN NIL)
                        :SPECIAL NIL)
                     #S(PRIM-OBJECT-SLOT
                        :NAME DATA
                        :REST-P NIL
                        :OFFSET 4
                        :OPTIONS (:TYPE ARRAY :REF-TRANS %ARRAY-DATA
                                  :REF-KNOWN #12# :SET-TRANS
                                  (SETF %ARRAY-DATA) :SET-KNOWN NIL)
                        :SPECIAL NIL)
                     #S(PRIM-OBJECT-SLOT
                        :NAME DISPLACEMENT
                        :REST-P NIL
                        :OFFSET 5
                        :OPTIONS (:TYPE INDEX :REF-TRANS
                                  %ARRAY-DISPLACEMENT :REF-KNOWN #12#
                                  :SET-TRANS (SETF %ARRAY-DISPLACEMENT)
                                  :SET-KNOWN NIL)
                        :SPECIAL NIL)
                     #S(PRIM-OBJECT-SLOT
                        :NAME DISPLACED-P
                        :REST-P NIL
                        :OFFSET 6
                        :OPTIONS (:TYPE T :REF-TRANS %ARRAY-DISPLACED-P
                                  :REF-KNOWN #12# :SET-TRANS
                                  (SETF %ARRAY-DISPLACED-P) :SET-KNOWN
                                  NIL)
                        :SPECIAL NIL)
                     #S(PRIM-OBJECT-SLOT
                        :NAME DISPLACED-FROM
                        :REST-P NIL
                        :OFFSET 7
                        :OPTIONS (:TYPE LIST :REF-TRANS
                                  %ARRAY-DISPLACED-FROM :REF-KNOWN #8#
                                  :SET-TRANS
                                  (SETF %ARRAY-DISPLACED-FROM)
                                  :SET-KNOWN NIL)
                        :SPECIAL NIL)
                     #S(PRIM-OBJECT-SLOT
                        :NAME DIMENSIONS
                        :REST-P T
                        :OFFSET 8
                        :OPTIONS NIL
                        :SPECIAL NIL))
             :SIZE 8
             :VARIABLE-LENGTH-P T)
```

## Example 4: Reducing the indirection through array-header

```lisp
(defun fn (a)
   (declare ((simple-array fixnum (5 5)) a))
   (print (aref a 1 0))
   (print (aref a 1 0))
   (print (aref a 1 0))
   (print (aref a 1 0))
   (print (aref a 1 0))
   (print (aref a 1 0))
   (print (aref a 1 0))
   (print (aref a 1 0))
   0)

(defun fn2 (a)
  (declare ((simple-array fixnum (5 5)) a))
  (let ((data (sb-kernel:%array-data a)))
    (print (aref data 5))
    (print (aref data 5))
    (print (aref data 5))
    (print (aref data 5))
    (print (aref data 5))
    (print (aref data 5))
    (print (aref data 5))
    (print (aref data 5))
    0))

disassembly for FN
Size: 283 bytes. Origin: #x227BA612
612:       498B4C2460       MOV RCX, [R12+96]               ; no-arg-parsing entry point
                                                            ; thread.binding-stack-pointer
617:       48894DF8         MOV [RBP-8], RCX
61B:       488B45F0         MOV RAX, [RBP-16]
61F:       488B4011         MOV RAX, [RAX+17]    ; <<-------- indirection through array-header
623:       488B5029         MOV RDX, [RAX+41]
627:       4883EC10         SUB RSP, 16
62B:       B902000000       MOV ECX, 2
630:       48892C24         MOV [RSP], RBP
634:       488BEC           MOV RBP, RSP
637:       E81C9CBAFD       CALL #x20364258                 ; #<FDEFN PRINT>
63C:       488B45F0         MOV RAX, [RBP-16]
640:       488B4011         MOV RAX, [RAX+17]    ; <<-------- indirection through array-header
644:       488B5029         MOV RDX, [RAX+41]
648:       4883EC10         SUB RSP, 16
64C:       B902000000       MOV ECX, 2
651:       48892C24         MOV [RSP], RBP
655:       488BEC           MOV RBP, RSP
658:       E8FB9BBAFD       CALL #x20364258                 ; #<FDEFN PRINT>

disassembly for FN2
Size: 263 bytes. Origin: #x22AFB5F2
5F2:       498B4C2460       MOV RCX, [R12+96]               ; no-arg-parsing entry point
                                                            ; thread.binding-stack-pointer
5F7:       48894DF8         MOV [RBP-8], RCX
5FB:       488B45F0         MOV RAX, [RBP-16]
5FF:       488B4011         MOV RAX, [RAX+17]    ; <<--- indirection is done only once   
603:       488945E8         MOV [RBP-24], RAX    ; <<--- simple-array is stored in stack
607:       488B45E8         MOV RAX, [RBP-24]    ; <<--- uses the stored value
60B:       488B5029         MOV RDX, [RAX+41]
60F:       4883EC10         SUB RSP, 16
613:       B902000000       MOV ECX, 2
618:       48892C24         MOV [RSP], RBP
61C:       488BEC           MOV RBP, RSP
61F:       E8348C86FD       CALL #x20364258                 ; #<FDEFN PRINT>
624:       488B45E8         MOV RAX, [RBP-24]    ; reuses the stored value, no indirection
628:       488B5029         MOV RDX, [RAX+41]
62C:       4883EC10         SUB RSP, 16
630:       B902000000       MOV ECX, 2
635:       48892C24         MOV [RSP], RBP
639:       488BEC           MOV RBP, RSP
63C:       E8178C86FD       CALL #x20364258                 ; #<FDEFN PRINT>
...