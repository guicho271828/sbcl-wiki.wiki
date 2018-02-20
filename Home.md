This is my personal memo for understanding the internals of SBCL's python compiler. It may contain wrong observations. **Anyone can edit/improve this wiki.** **Sorry I just noticed that Github turns "restrict editing to collaborator" flag on by default.**

Useful resources:

+ [[IR1 optimization macros]]
+ [[Irritating shorthands]]
+ [[compilation phases]]
+ [[Object representation (immediate, objects, arrays)]]

cf.

* http://www.cs.cmu.edu/~ram/pub/lfp.ps
* http://www.doc.gold.ac.uk/~mas01cr/papers/s32008/sbcl.pdf
* http://www.sbcl.org/sbcl-internals/
* http://keens.github.io/blog/2014/12/02/vopdeyou-bu/
* https://www.pvk.ca/Blog/2014/08/16/how-to-define-new-intrinsics-in-sbcl/
* https://pvk.ca/Blog/Lisp/hacking_SSE_intrinsics-part_1.html
* https://www.pvk.ca/Blog/2013/06/05/fresh-in-sbcl-1-dot-1-8-sse-intrinsics/

TODO:

+ LVARs
+ Combination
+ flow-based constraint propagation details
+ IR2
+ object representation
+ tags
+ widetag
+ arrays, saet -- specialized array element type
+ structures
+ VOPs
+ SCS
+ calling conventions
