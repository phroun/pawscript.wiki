### PawScript Language Manual
# Anonymous Macro or Lambda λ

> An unnamed macro that is passed around or stored in a variable as a value, to be executed later, or to be executed immediately and then disposed of.

```
{macro (
  add $1, 1
)} 3 => n
print n    # This ridiculous example will print 4.
```
