### PawScript Language Manual

# Sequence Chaining Operators

> Sequence Chaining Operators are divisions between multiple commands that can impact whether or not the next command runs, based upon the [[Success Status]] of the previous ommand.

## Statement Separator — (;) Semicolon or Newline

The simplest chaining operator is semicolon:

```pawscript
a; b; c
```

It simply means one command happens after the other.

When commands are on lines by themselves, there is no need for the semicolon:

```pawscript
a
b
c
```

# Dependent on Success — (&) Ampersand

An ampersand causes the following command to be **skipped** if the prior executed command had a [[Failure Status]].
In other words, the following command happens only after a [[Success Status]].

```pawscript
a & b
```

If newlines and ampersand are present in any combination, the ampersand takes precedent.

The reserved word `then` can also be used in place of the ampersand.

```pawscript
a then b
```

# Dependent on Failure — (|) Vertical Bar

A vertical bar (also known as pipe) causes the following command to be skipped if the prior executed command had a [[Successful Status]].
In other words, the following command hapens only after a [[Failure Status]].

```pawscript
a | b
```

The reserved word `else` can also be used in place of the vertical bar.

```pawscript
a else b
```

-----

See Also: [[Inverting Operator]]