### PawScript Language Manual

# Chaining Operators

## Unconditional Sequence

## Statement Separator — (;) Semicolon or Newline

> The Statement Separator goes between two statements that are intended to be executed sequentially.

The simplest chaining operator is [[semicolon]]:

```bash
a; b; c
```

It simply means one statement happens after the other.

When [[statements]] are on lines by themselves, there is no need for the semicolon, but they still happen one after another:

```js
a
b
c
```

## Success Chaining Operators

> Success Chaining Operators are divisions between multiple [[statements]] that determine whether the next statement runs based upon the [[Success Status]] of the previous statement.

### Dependent on Success — (&) Ampersand

> An ampersand causes the following statement to be **skipped** if the prior executed statement had a [[Failure Status]].
In other words, the following statement happens only after a [[Success Status]].

```bash
a & b     # "b" only happens if operation "a" succeeded
```

If [[newline]]s and [[ampersand]] are present in any combination, the ampersand takes precedent.

The reserved word [[then]] can also be used in place of the ampersand.

```ada
a then b
```

### Dependent on Failure — (|) Vertical Bar

> A [[vertical bar]] (also known as [[pipe]]) causes the following statement to be skipped if the prior executed statement had a [[Success Status]].
In other words, the following statement happens only after a [[Failure Status]].

```bash
a | b     # "b" only happens if operation "a" failed
```

The reserved word [[else]] can also be used in place of the vertical bar.

```ada
a else b
```

## Result Chaining Operators

### Into Next Argument — (~>) Short Chain

> The Short Chain Operator takes the [[Formal Result]] of the preceding statement and makes it the first positional argument of the following statement.

```txt
add 5, ~x
~> mul 2      # Add the value of x to 5 then multiply it by 2.
```

### Into Final Argument — (~~>) Long Chain

> The Long Chain Operator takes the [[Formal Result]] of the preceding statement and makes it the final positional argument of the next statement.

```txt
add 5, ~x
~~> sub 100     # Add the value of x 5o 5 then subtract it from 100.
```

### Chaining Assignment Operator (=>)

> This operator performs an [[Assignment]] to put the previous result into the variable or [[Unpacking]] List that follows:

```
~studentScores => (name:, class:, score1, score2, score3)
```
This is equivalent to the following:
```
(name:, class:, score1, score2, score3): {~studentScores}
```

-----
See Also: [[Inverting Operator]]