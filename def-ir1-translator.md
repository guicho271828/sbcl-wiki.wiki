```
Parse a DEFMACRO-style lambda-list, setting things up so that a
compiler error happens if the syntax is invalid.

Define a function that converts a special form or other magical
thing into IR1. LAMBDA-LIST is a defmacro style lambda
list. START-VAR, NEXT-VAR and RESULT-VAR are bound to the start and
result continuations for the resulting IR1. KIND is the function
kind to associate with NAME.
FIXME - Translators which accept implicit PROGNs fail on improper
input, e.g. (LAMBDA (X) (CATCH X (BAZ) . 3))
This is because &REST is defined to allow a dotted tail in macros,
and we have no implementation-specific workaround to disallow it.
```