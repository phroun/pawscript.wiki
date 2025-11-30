### PawScript Language Manual
# Assignment (Statement Type)

## Simple
```
x: 3
```

## Dynamic
```
varName: x
~varName: 3
```

## Positional Unpacking
```
position: {list 10, 5}
(x, y): ~position
```

## Named Unpacking
```
object: {list 10, 5, color: "red"}
(x, color:, y): ~object
```
Notice how named arguments do not interfere with the unpacking sequence of positional arguments.

## Renamed Unpacking
```
object: {list 10, 5, color: "red"}
(x, myColor: color, y): ~object
```

------
See also: [[Assignment Operator]]