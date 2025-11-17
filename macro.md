They are defined as follows:
```pawscript
macro greet(
   echo "Hello, $1."
)
```

This is actually invoking a command named "macro" using a combination of [[Syntactic Sugar]] and a [[Block]]-type argument.

The way to write this without the sugar is:

```pawscript
macro "greet", (echo "Hello, $i.")
```

It can be written across multiple lines whether or not the sugar is used, but it is placed on one line here so you can see how is really just normal command syntax.  All the sugar does is allow the quotes and comma to be omitted whenever an opening parenthesis follows after a bare symbol.

-----

See [[Macros]] for additionnal information on macros, including **Argument Substitution**.