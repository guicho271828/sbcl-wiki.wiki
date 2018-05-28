This is my personal memo for understanding the internals of SBCL's native compiler Python (--- which has nothing to do with a recent programming language named Python. Think of it as a kind of "GCC compiler" or "LLVM compiler"). It may contain wrong observations. **Anyone can edit/improve this wiki.** **Sorry I just noticed that Github turns "restrict editing to collaborator" flag on by default.**

Useful resources:

+ [[IR1 optimization macros]]
+ [[Irritating shorthands]]
+ [[compilation phases]]
+ [[Object representation (lowtags, widetags, memory consumption, arrays)]]
+ [[VOP Example: equivalent of C's ＜＜ operator]]
+ [[VOP Example: SSE-ADD]]
+ [[VOP Example: NOP for debugging the disassembly]]

cf.

* [SBCL: a Sanely-Bootstrappable Common Lisp](http://www.doc.gold.ac.uk/~mas01cr/papers/s32008/sbcl.pdf) --- SBCL cross-compilation mechanism
* http://www.sbcl.org/sbcl-internals/ --- not detailed enough
* pkhuong articles
  * https://www.pvk.ca/Blog/2014/08/16/how-to-define-new-intrinsics-in-sbcl/ 
  * https://pvk.ca/Blog/Lisp/hacking_SSE_intrinsics-part_1.html
  * https://www.pvk.ca/Blog/2013/06/05/fresh-in-sbcl-1-dot-1-8-sse-intrinsics/
  * https://www.pvk.ca/Blog/2013/04/13/starting-to-hack-on-sbcl/
* http://keens.github.io/blog/2014/12/02/vopdeyou-bu/ --- example of adding SSE-ADD VOP (jp)
* from CMUCL
  * [The Python Compiler for CMU Common Lisp](http://www.cs.cmu.edu/~ram/pub/lfp.ps) --- older, 12 page paper.
  * [Internal design of CMU common Lisp on the IBM RT PC.](http://repository.cmu.edu/cgi/viewcontent.cgi?article=2652&context=compsci) --- old paper scan.
  * [Internal of CMUCL](http://common-lisp.net/project/cmucl/doc/CMUCL-design.pdf) --- seems more up-to-date. 

TODO:

+ LVARs
+ Combination
+ flow-based constraint propagation details
+ IR2
+ VOPs
+ SCS
+ calling conventions
