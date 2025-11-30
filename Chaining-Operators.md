### PawScript Language Manual

# Sequence Chaining Operators

> Sequence Chaining Operators are divisions between multiple statements that can impact whether or not the next statement runs, based upon the [[Success Status]] of the previous statement.

## Statement Separator — (;) Semicolon or Newline

> The Statement Separator goes between two statements that are intended to be executed sequentially.

The simplest chaining operator is semicolon:

```bash
a; b; c
```

It simply means one statement happens after the other.

When statements are on lines by themselves, there is no need for the semicolon:

```js
a
b
c
```

## Dependent on Success — (&) Ampersand

> An ampersand causes the following statement to be **skipped** if the prior executed statement had a [[Failure Status]].
In other words, the following statement happens only after a [[Success Status]].

```bash
a & b
```

If newlines and ampersand are present in any combination, the ampersand takes precedent.

The reserved word `then` can also be used in place of the ampersand.

```ada
a then b
```

## Dependent on Failure — (|) Vertical Bar

> A vertical bar (also known as pipe) causes the following statement to be skipped if the prior executed statement had a [[Success Status]].
In other words, the following statement happens only after a [[Failure Status]].

```bash
a | b
```

The reserved word `else` can also be used in place of the vertical bar.

```ada
a else b
```

-----

See Also: [[Inverting Operator]]