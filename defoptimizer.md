```
Create a function which parses combination args according to WHAT
and LAMBDA-LIST, where WHAT is either a function name or a list
(FUN-NAME KIND) and does some KIND of optimization.

The FUN-NAME must name a known function. LAMBDA-LIST is used
to parse the arguments to the combination as in DEFTRANSFORM. If
the argument syntax is invalid or there are non-constant keys,
then we simply return NIL.

The function is DEFUN'ed as FUNCTION-KIND-OPTIMIZER. Possible
kinds are DERIVE-TYPE, OPTIMIZER, LTN-ANNOTATE and IR2-CONVERT. If
a symbol is specified instead of a (FUNCTION KIND) list, then we
just do a DEFUN with the symbol as its name, and don't do anything
with the definition. This is useful for creating optimizers to be
passed by name to DEFKNOWN.

If supplied, NODE-VAR is bound to the combination node being
optimized. If additional VARS are supplied, then they are used as
the rest of the optimizer function's lambda-list. LTN-ANNOTATE
methods are passed an additional POLICY argument, and IR2-CONVERT
methods are passed an additional IR2-BLOCK argument.
```