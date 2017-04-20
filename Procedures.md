There are 3 types of procedures:

- PrimitiveProcedure
- NativeProcedure
- Procedure

# Procedure

- Defined for normal, `lambda` expressions defined inside of the Scheme programming language proper.

# NativeProcedure

- Defined for non-Scheme-implemented procedures, such as `+` and `-`. These must be implemented with C++. They are initialized with `std::function<std::vector<shaka::NodePtr>(std::vector<shaka::NodePtr>, shaka::EnvPtr>`.
- These have normal call semantics -- the arguments are explicitly evaluated before they are sent to the NativeProcedure to be evaluated as a part of the procedure call.

# PrimitiveProcedure

- Defined for non-Scheme procedures that must have non-normal call semantics, such as `define` and `lambda`.
    - For example, in `(define a 1)`, the `a` symbol must not be evaluated as a variable reference, as it is the variable 
      that is being defined in the primitive expression.