"descriptors" are "tagged objects", that is they represent lisp objects.
A descriptor-reg "can hold a lisp object", either a pointer or an immediate *in boxed form*.
A non-descriptor-reg can hold *anything*, but it won't be updated when a GC occurs.