R7RS, or the Revised^7 Report on the Algorithmic Language Scheme, specifies only one macro system, specifically, the `(syntax-rules)` system in contrast to R6RS's `(syntax-case)` system.

Macros are famous in Scheme to use since they practically allow for creation of a new domain-specific language as a direct feature of scheme. Macros are extremely powerful since they manipulate expressions directly, meaning they are essentially functions that map from expression forms to expression forms. In other words, macros are a construct by which one can directly extend the Scheme language inside of Scheme itself.

# Challenges

Unfortunately, implementing macros is non-trivial, primarily because of a few features:

- **Hygiene.** Scheme macros, in contract to C preprocessor macros, are not simple copy-and-paste macros. Even if arguments to a macro would shadow internal symbol names in a macro definition, they are guaranteed to be different due to how a macro implements lexical scoping and binding in a macro expansion phase.

- **Non-closed form pattern matching.** The presence of ellipsis-containing macros means that Scheme macros can potentially parse in complex subpatterns any amount of times, and expand parts of those subpatterns arbitrarily. This is best exemplified by this syntax rule in the `(let)` macro definition as given by R7RS:

    ((let ((name val) ...) body1 body2 ...)
    ((lambda (name ...) body1 body2 ...)
    val ...))

  - Here, `((name val) ...)` has its one subpattern expanded differently in two different places:
    - `(name ...)`
    - `val ...`
  - This requires that each ellipsis establish a kind of "scope" to be respected at substitution time into a template. Such
    a scope must be prepared as a pattern is parsed, and violations of scope such as the following must be respected:

    ; Since name and body2 come from two different ellipsis
    ; subpatterns, they may not have matching lengths.
    ; This is considered invalid or at least improper with
    ; (syntax-rules) macros.
    ((name body2) ...)

-