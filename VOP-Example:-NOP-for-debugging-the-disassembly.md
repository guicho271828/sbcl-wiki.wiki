While debugging and optimizing the compiled assembly sequence,
it sometimes becomes difficult to identify which lisp code refers to
which specific instructions in the assembly.

```lisp
(defun ff-heuristic/rpg (state)
    "FF-heuristics based on a relaxed planning graph."
    (declare (optimize (speed 3) (safety 0) (space 3) (debug 0)))

    ;; ... 120 LOC code, where most of the code are produced by macros, with recursions and tagbody
    ;;     --- too large for a lisp program!

    cost)))

(disassemble #'ff-heuristic/rpg)  ; ugh...

; disassembly for FF-HEURISTIC/RPG
; Size: 58413 bytes. Origin: #x22CD9AED (segment 1 of 2)
; D9AED:       4C8945D8         MOV [RBP-40], R8              ; no-arg-parsing entry point
; D9AF1:       488B05B8F3FFFF   MOV RAX, [RIP-3144]           ; #(496 496 496 496 ...)
; D9AF8:       488945C0         MOV [RBP-64], RAX
; D9AFC:       488B05B5F3FFFF   MOV RAX, [RIP-3147]           ; #(496 496 0 0 ...)
; D9B03:       488945C8         MOV [RBP-56], RAX
...
```

While arguably there is a room for improvement in the readability of disassembly on SBCL side, there is also an easy way to address this problem. Just insert a code like `(print :label)`, and you can easily grep the disassembly for the `#<FDEFN PRINT>` and `:label`.

```lisp
(defun fn (a)
  (fill a 2 :end 2)
  (print :aaa)
  (fill a 3 :start 3))
```

```diff
 ; disassembly for FN
 ; Size: 113 bytes. Origin: #x2278FE71
 ; 71:       498B4C2460       MOV RCX, [R12+96]                ; no-arg-parsing entry point
                                                              ; thread.binding-stack-pointer
 ; 76:       48894DF8         MOV [RBP-8], RCX
 ; 7A:       488D4424F0       LEA RAX, [RSP-16]
 ; 7F:       4883EC20         SUB RSP, 32
 ; 83:       488B55E8         MOV RDX, [RBP-24]
 ; 87:       BF04000000       MOV EDI, 4
 ; 8C:       BEBF873A20       MOV ESI, #x203A87BF              ; :END
 ; 91:       488978F0         MOV [RAX-16], RDI
 ; 95:       B908000000       MOV ECX, 8
 ; 9A:       488928           MOV [RAX], RBP
 ; 9D:       488BE8           MOV RBP, RAX
 ; A0:       E8D320B9FD       CALL #x20321F78                  ; #<FDEFN FILL>
 ; A5:       4883EC10         SUB RSP, 16
+; A9:       488B1560FFFFFF   MOV RDX, [RIP-160]               ; :AAA
+; B0:       B902000000       MOV ECX, 2
+; B5:       48892C24         MOV [RSP], RBP
+; B9:       488BEC           MOV RBP, RSP
+; BC:       E89743BDFD       CALL #x20364258                  ; #<FDEFN PRINT>
 ; C1:       488B55E8         MOV RDX, [RBP-24]
 ; C5:       BF06000000       MOV EDI, 6
 ; CA:       BE2F843A20       MOV ESI, #x203A842F              ; :START
 ; CF:       48897DF0         MOV [RBP-16], RDI
 ; D3:       B908000000       MOV ECX, 8
 ; D8:       FF7508           PUSH QWORD PTR [RBP+8]
 ; DB:       E99820B9FD       JMP #x20321F78                   ; #<FDEFN FILL>
 ; E0:       CC10             BREAK 16                         ; Invalid argument count trap
```

However, let's give it one more shot.
First of all, above method is sometimes still difficult to tell which instructions are for `print` and
which instructions are for the rest of the code.
If you are not so familiar with x86 instructions, this is a problem.

Secondly, putting additional function call may alter the register assignments, or even alter the code layout,
thus making the comparison before and after inserting `(print :label)` difficult.

So here is my idea: Inserting a small function that compiles to a single NOP instruction.
Being an efficient compiler, SBCL rarely emits NOP instruction by itself.
Unless the form is copied around by macros, one NOP exactly represent one NOP that you inserted.
This small function takes no argument, thus does not affect the register allocation.
Also, being small, it is less likely to cause the code layout to be magically altered by ir2 compiler.

```lisp
(in-package :nop)

(sb-c:defknown nop () null (sb-c::always-translatable) ; see function attribute section in [1]
  :overwrite-fndb-silently t)

(in-package "SB-VM")

(define-vop (nop::nop)
  (:policy :fast-safe)
  (:translate nop::nop)
  (:results (result :scs (descriptor-reg))) ; see Primitive Types section in [2]
  (:result-types list)
  (:generator 4
              (inst nop)))
(in-package :nop)

(defun fn (a)
  (fill a 2 :end 2)
  (nop)
  (fill a 3 :start 3))
```
+ [1] https://github.com/guicho271828/sbcl-wiki/wiki/function-attributes
+ [2] https://github.com/guicho271828/sbcl-wiki/wiki/Irritating-shorthands#ptype--primitive-types


```diff
 ; disassembly for FN
 ; Size: 88 bytes. Origin: #x225D39D4
 ; 9D4:       498B4C2460       MOV RCX, [R12+96]               ; no-arg-parsing entry point
                                                               ; thread.binding-stack-pointer
 ; 9D9:       48894DF8         MOV [RBP-8], RCX
 ; 9DD:       488D4424F0       LEA RAX, [RSP-16]
 ; 9E2:       4883EC20         SUB RSP, 32
 ; 9E6:       498BD0           MOV RDX, R8
 ; 9E9:       BF04000000       MOV EDI, 4
 ; 9EE:       BEBF873A20       MOV ESI, #x203A87BF             ; :END
 ; 9F3:       488978F0         MOV [RAX-16], RDI
 ; 9F7:       B908000000       MOV ECX, 8
 ; 9FC:       488928           MOV [RAX], RBP
 ; 9FF:       488BE8           MOV RBP, RAX
 ; A02:       E871E5D4FD       CALL #x20321F78                 ; #<FDEFN FILL>
 ; A07:       4C8B45E8         MOV R8, [RBP-24]
+; A0B:       90               NOP
 ; A0C:       498BD0           MOV RDX, R8
 ; A0F:       BF06000000       MOV EDI, 6
 ; A14:       BE2F843A20       MOV ESI, #x203A842F             ; :START
 ; A19:       48897DF0         MOV [RBP-16], RDI
 ; A1D:       B908000000       MOV ECX, 8
 ; A22:       FF7508           PUSH QWORD PTR [RBP+8]
 ; A25:       E94EE5D4FD       JMP #x20321F78                  ; #<FDEFN FILL>
 ; A2A:       CC10             BREAK 16                        ; Invalid argument count trap
```

OK, you could say that this does not take into account that the original `print` version could take a tag.
So here is another take.

```lisp
(in-package :nop)

(sb-c:defknown nop2 (*) null (sb-c::always-translatable)
  :overwrite-fndb-silently t)

(in-package "SB-VM")

(define-vop (nop::nop2)
  (:policy :fast-safe)
  (:translate nop::nop2)
  (:args (thing :scs (descriptor-reg)))
  (:arg-types t)
  (:results (result :scs (descriptor-reg)))
  (:result-types list)
  (:generator 4
              (inst nop)))

(in-package :nop)

(defun fn (a)
  (fill a 2 :end 2)
  (nop2 :aaa)
  (fill a 3 :start 3))
```

```diff
 ; disassembly for FN
 ; Size: 95 bytes. Origin: #x2275E604
 ; 04:       498B4C2460       MOV RCX, [R12+96]                ; no-arg-parsing entry point
                                                               ; thread.binding-stack-pointer
 ; 09:       48894DF8         MOV [RBP-8], RCX
 ; 0D:       488D4424F0       LEA RAX, [RSP-16]
 ; 12:       4883EC20         SUB RSP, 32
 ; 16:       498BD0           MOV RDX, R8
 ; 19:       BF04000000       MOV EDI, 4
 ; 1E:       BEBF873A20       MOV ESI, #x203A87BF              ; :END
 ; 23:       488978F0         MOV [RAX-16], RDI
 ; 27:       B908000000       MOV ECX, 8
 ; 2C:       488928           MOV [RAX], RBP
 ; 2F:       488BE8           MOV RBP, RAX
 ; 32:       E84139BCFD       CALL #x20321F78                  ; #<FDEFN FILL>
 ; 37:       4C8B45E8         MOV R8, [RBP-24]
+; 3B:       488B056EFFFFFF   MOV RAX, [RIP-146]               ; :AAA
+; 42:       90               NOP
 ; 43:       498BD0           MOV RDX, R8
 ; 46:       BF06000000       MOV EDI, 6
 ; 4B:       BE2F843A20       MOV ESI, #x203A842F              ; :START
 ; 50:       48897DF0         MOV [RBP-16], RDI
 ; 54:       B908000000       MOV ECX, 8
 ; 59:       FF7508           PUSH QWORD PTR [RBP+8]
 ; 5C:       E91739BCFD       JMP #x20321F78                   ; #<FDEFN FILL>
 ; 61:       CC10             BREAK 16                         ; Invalid argument count trap
```

This is a hack, but serves my purpose.