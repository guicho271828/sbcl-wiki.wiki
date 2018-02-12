```
(This is similar to DEF-IR1-TRANSLATOR, except that we pass if the
syntax is invalid.)

Define a macro-like source-to-source transformation for the
function NAME. A source transform may "pass" by returning a
non-nil second value. If the transform passes, then the form is
converted as a normal function call. If the supplied arguments are
not compatible with the specified LAMBDA-LIST, then the transform
automatically passes.

Source transforms may only be defined for functions. Source
transformation is not attempted if the function is declared
NOTINLINE. Source transforms should not examine their arguments.
A macro lambda list which destructures more than one level would
be legal but suspicious, as inner list parsing "examines" arguments.
If it matters how the function is used, then DEFTRANSFORM should
be used to define an IR1 transformation.

If the desirability of the transformation depends on the current
OPTIMIZE parameters, then the POLICY macro should be used to
determine when to pass.

Note that while a compiler-macro must deal with being invoked when its
whole form matches (FUNCALL <f> ...) so that it must skip over <f> to find
the arguments, a source-transform need not worry about that situation.
Any FUNCALL which is eligible for a source-transform calls the expander
with the form's head replaced by a compiler representation of the function.
Internalizing the name avoids semantic problems resulting from syntactic
substitution. One problem would be that a source-transform can exist for
a function named (SETF X), but ((SETF X) arg ...) would be bad syntax.
Even if we decided that it is ok within the compiler - just not in code
given to the compiler - the problem remains that changing (FUNCALL 'F x)
to (F x) is wrong when F also names a local functionoid.
Hence, either a #<GLOBAL-VAR> or #<DEFINED-FUN> appears in the form head.
```