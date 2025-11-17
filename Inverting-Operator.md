The inverting operator (!) can be prefixed before any command, or before an immediately-executed block, to invert the [[Success Status]] to [[Failure Status]] or vice-versa.

```pawscript

!eq {get x}, 20  # Will be true if x is NOT equal to 20

!(x | y | z)  # Will be false if either x, or y, or z is true
```

See also [[Chaining Operators]]
