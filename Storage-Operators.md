### PawScript Language Manual
# Storage Operators

## Store (:)

> The [[colon]] is known as the [[Assignment Operator]].  At the statement position, it causes an [[Assignment]], and in an argument position, it creates a [[Named Argument|Named Arguments]].

```
x: 3
```
See also: [[Unpacking]]


-----
## Retrieve Value (~)

> This is known as the [[tilde]], [[tilde operator]], or [[Value Operator]].

```
print ~x
```
See also: [[String Interpolation]]


-----
## Existence (?)
> Also known as the [[Existence Operator]].

```
if ?x then "It exists!"
```
See also: [[String Interpolation]]


-----
## Indexed Accessor (space)

> Space only qualifies as the indexed accessor when it follows a [[list (type)]] or [[structarray (type)]] value.  For its meaning in other situations, see [[Unit Combination]].

```
print ~myArr 3
```
See [[Indexed Accessor]]

## Named Accessor (.)

> Period only qualifies as the named accessor when it follows a [[list (type)]] or [[struct (type)]].  Space is permitted on either side of the accessor dot.

```
print ~student.name
```
See [[Named Accessor]]