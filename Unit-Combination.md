### PawScript Language Manual
# Unit Combination

> When the PawScript command parser expects a single value to be given, such as for an [[argument|Arguments]], and it receives more than one unit, it applies a set of rules to arrive at the final value.

Before we describe the Unit Combination rules, we need to define the different types of Units:

| Unit Type | Description |
|-----------|-------------|
| None | This is the starting unit, before anything else is encountered |
| Nil | Literal like `nil` or [[nil (type)]] Value |
| Bool | Literal like `true` or [[bool (type)]] Value |
| Symbol | Literal like `order` or [[symbol (type)]] Value |
| Number | Literal like `4.2` or [[int (type)]] or [[float (type)]] Value |
| String | Literal like `"Quoted"` or [[string (type)]] Value |
| Paren | Literal like `(item)` or [[block (type)]] Value |
| Complex with Accessor | [[list (type)]], [[struct (type)]], [[structarray (type]]] |
| Complex Other | [[channel (type)]], [[macro (type)]], etc... |

# Combination Rules

Coming Next