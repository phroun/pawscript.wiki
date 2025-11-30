### PawScript Language Manual
# Anonymous Macro or Lambda λ

> An unnamed macro that is passed around or stored in a variable as a value, to be executed later, or to be executed immediately and then disposed of.

```
{macro (
  add $1, 1
)} 3 => n
print n    # This ridiculous example will print 4.
```

A macro cannot call itself by name, since at the time of its definition, it hasn't been defined yet.
But, saving a Lambda into a variable, then passing it into itself allows you to implement recursion:

```
recurse: {macro (
  print "$2"
  if {neq $2, 0}
  then call $1, $1, {sub $2, 1}
)}

call ~recurse, ~recurse, 20  # Count from 20 down to 0
```