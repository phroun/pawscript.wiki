### PawScript Language Manual
# Chaining Assignment Operator (=>)

> This operator performs an assignment to put the previous result into the variable or [[Unpacking]] List that follows:

```
~studentScores => (name:, class:, score1, score2, score3)
```
This is equivalent to the following:
```
(name:, class:, score1, score2, score3): {~studentScores}
```

-----
See also: [[Assignment Operator]], [[Chaining Operators]]
