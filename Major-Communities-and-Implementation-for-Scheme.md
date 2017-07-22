# Major Implementations

There are several major implementations for Scheme at the time of writing, of note:

- **Racket** - Racket used to be called PLT Scheme until the language diverged to a larger scope than just Scheme. It is possible to implementing Scheme as a domain-specific language (DSL) within Racket
- **GNU Guile** - The GNU project sports its own Scheme implementation running on the GNU Guile virtual machine. It is quite mature and still active in development, although it could be considered overshadowed against the high popularity of GNU Emacs's `elisp`.
- **Chez Scheme** - Chez Scheme is maintained at Cisco Systems, and is the main work of R. Kent Dybvig, who has written prolifically on Scheme and related concepts for Scheme.
- **Gambit Scheme**
- **Chicken Scheme**
- **Chibi Scheme** - The main reference implementation for the R7RS standard. Maintained by Alex Shinn, who was also on the committee for the R7RS standard.

# Communities to Watch

As of the time of writing, there are a few communities that are friendly to Scheme implementors. Here are a couple that have helped me:

- Racket - Racket's community is closely tied to top researchers who actively maintain Racket and perform research on it, not to mention the wider non-academic community. Scheme's macro systems has been closely tied to the research that has been performed on Racket and its earlier iterations as PLT Scheme.
- GNU Guile - Guile is actively maintained, and even still in the stages of innovations -- Guile, as of the time of writing, recently did its virtual machine architecture to transition from a stack to a register-based one, and just-in-time compilation to native code for execution is still to come. Taking inspiration from GNU Guile can be a powerful idea.