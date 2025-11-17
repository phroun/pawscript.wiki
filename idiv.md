Divides the first argument by the product of all remaining arguments.

The result will be an integer.

PawScript uses floor semantics, so: 3 div 2 = 1 (because floor 1.5) whereas -3 div 2 = -2 (because floor -1.5)

If any of the remaining arguments is zero, the operation will fail and return nil.
