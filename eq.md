# cmp::eq

> Triggers [[Success Status]] and **[[returns]]** [[true|true (value)]] if all arguments are equal, otherwise triggers [[Failure Status]] and **[[returns]]** [[false|false (value)]].

If only a single argument is given, and it is a list, the members of the top level of the list are used for this comparison.

```swift

if {eq 5, ~x, ~y}
then (
  print "All values are equal to 5"
)

```