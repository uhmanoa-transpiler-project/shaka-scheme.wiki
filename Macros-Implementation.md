R7RS, or the Revised^7 Report on the Algorithmic Language Scheme, specifies only one macro system, specifically, the `(syntax-rules)` system in contrast to R6RS's `(syntax-case)` system.

Macros are famous in Scheme to use since they practically allow for creation of a new domain-specific language. Macros are extremely powerful since they manipulate expressions directly, meaning they are essentially functions that map from expression forms to expression forms. In other words, macros are a construct by which one can directly extend the Scheme language inside of Scheme itself.

# Challenges

Unfortunately, implementing macros is non-trivial, primarily because of a few features:

- **Hygiene.** Scheme macros, in contract to C preprocessor macros, are not simple copy-and-paste macros. Even if arguments to a macro would shadow internal symbol names in a macro definition, they are guaranteed to be different due to how a macro implements lexical scoping and binding in a macro expansion phase.

- **Non-closed form pattern matching.** The presence of ellipsis-containing macros means that Scheme macros can potentially parse in complex subpatterns any amount of times, and expand parts of those subpatterns arbitrarily. This is best exemplified by this syntax rule snippet in the `(let)` macro definition as given by R7RS:

```
     ((let ((name val) ...) body1 body2 ...)
     ((lambda (name ...) body1 body2 ...)
     val ...))
```

  - Here, `((name val) ...)` has its one subpattern expanded differently in two different places:
    - `(name ...)`
    - `val ...`
  - This requires that each ellipsis establish a kind of "scope" to be respected at substitution time into a template. Such
    a scope must be prepared as a pattern is parsed, and violations of scope such as the following must be respected:

```
    ; Since name and body2 come from two different ellipsis
    ; subpatterns, they may not have matching lengths.
    ; This is considered invalid or at least improper with
    ; (syntax-rules) macros.
    ((name body2) ...)
```

# Pattern

The `shaka::macro::Pattern` class represents the fundamental representation of a macro pattern in Shaka Scheme. It is initialized with a `DataNode` that represents the pattern to match to. It also implements a main `match(DataNode)` function that determines whether another `DataNode` matches the pattern.

The `Pattern` class also keeps track of bindings between a pattern and a matched expression as it goes through the `match(DataNode)` process. Thus, after a successful `match`, the Pattern will hold the correct bindings to be substituted into a macro `Template`.

# Ellipsis and Binding to Sub-patterns

To account for the special case of ellipsis-containing patterns, we have created a special scope-holding environment-like class called `EllipsisScope`.

When a macro call such as `(a b) (1 2) (x y)` matches to something such as: `(name val) ...`, then it will result in an environment that looks like the following:

```
{
  name : (a 1 x)
  val  : (b 2 y)
}
```

This ensures that each identifier holds the correct expanded form of any identifier primitives in that scope.

## Expansion using EllipsisScope

Expansion consists of, for each identifier in the subpattern suffixed by the ellipsis, to iterate through each "column" of the list, and build the expanded form. For example:

```
; Note that, of course, some of these are not
; going to be valid syntactic forms once they are
; evaluated at run-time after macro expansion.
(name ...) ==> (a 1 x)
(val ...) ==> (b 2 y)
((name val) ...) => ((a b) (1 2) (x y))
```

## Handling "Scope" Collision

It's simple -- if two identifiers in the match-bindings table refer to two different EllipsisScope instances, then they hail from two different scopes and the macro expansion is invalid.