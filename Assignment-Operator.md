### PawScript Language Manual

# Assignment Operators

## Assignment Operator (:)

At the [[Statement|Statements]] position, the **Assignment Operator** causes an [[Assignment]] operation to occur.

In an [[Argument|Arguments]] position, it creates a [[Named Argument|Named Arguments]].

In an [[Unpacking]] [[Assignment]], it unpacks (and potentially renames) a [[Named Argument|Named Argument]].

## Chaining Assignment Operator (=>)

> This operator performs an assignment to put the previous result into the variable or [[Unpacking]] List that follows:

```
~studentScores => (name:, class:, score1, score2, score3)
```
This is qquivalent to writing:
```
(name:, class:, score1, score2, score3): {~studentScores}
```
