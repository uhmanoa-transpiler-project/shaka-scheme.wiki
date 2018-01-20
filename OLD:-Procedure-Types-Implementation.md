There are 3 types of procedures:

- PrimitiveProcedure
- NativeProcedure
- Procedure

# Procedure

- Defined for normal, `lambda` expressions defined inside of the Scheme programming language proper. These are initialized with their list forms, but do not automatically determine the properties of the arity of the procedure from the constructor. Instead, `shaka::eval::Lambda()` will take a list in the form of a `(lambda ...)` procedure call and then determine these.


# NativeProcedure

- Defined for non-Scheme-implemented procedures, such as `+` and `-`. These must be implemented with C++. They are initialized with `std::function<std::vector<shaka::NodePtr>(std::vector<shaka::NodePtr>, shaka::EnvPtr>`.
- These have normal call semantics -- the arguments are explicitly evaluated before they are sent to the NativeProcedure to be evaluated as a part of its method, `call`. 

# PrimitiveProcedure

- Defined for non-Scheme procedures that must have non-normal call semantics, such as `define` and `lambda`.
    - For example, in `(define a 1)`, the `a` symbol must not be evaluated as a variable reference, as it is the variable 
      that is being defined in the primitive expression.
- Arguments to a procedure call that calls with a PrimitiveProcedure will *not* evaluate its arguments before evaluation by the internal `std::function`. This allows for arbitrary, C++-coded procedures on lists to be written, and lays the groundwork for implementation of primitive expressions as well as macro definitions and calls.
