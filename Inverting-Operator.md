### PawScript Language Manual

# Inverting Operator

> The inverting operator (!) can be prefixed before any statement, including before an immediately-executed block, to invert its [[Success Status]] into a [[Failure Status]] or vice-versa.

```md

$${\color{red}Red}$$!eq {get x}, 20  # Will be true if x is NOT equal to 20

!(x | y | z)  # Will be false if either x, or y, or z is true
```

See also [[Chaining Operators]]
