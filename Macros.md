# Macros Defined

A macro is just a user-defined command, formed by attaching a [[block]] to a command name.

See the [[macro]] command for information on how macros are defined.

### Argument Substitution

Inside of the Macro's block, argument substitution occurs as foloows:

| Marker | Substituted With |
| --- | ---- |
| $# | The number of arguments |
| $* | The complete set of comma separated arguments, including quotes or parenthesis as applicable. |
| $1 | The first argument |
| $2 | The second argument |
| $@ | A block containing the arguments |

-----

#### Macro Management

[[macro]] / [[call]] / [[macro_list]] / [[get_macro]] / [[macro_delete]] / [[macro_clear]]