# Primitive Types
> These types are generally passed [[by value]], and are easily [[serialized]].

| Type Name | Example Values |
| ---- | ---- |
| [[undefined (type)]] | undefined |
| [[nil (type)]] | nil |
| [[bool (type)]] | false, true |
| [[int (type)]] | -20, -5, 2, 10489 |
| [[float (type)]] | -2.0, 0.325, 9204.4 |
| [[token (type)]] | A token to resume a coroutine or generator |
| [[symbol (type)]] | red, orange, name |

# Maybe Stored Types
> These types, depending on the size of their content, may be passed [[by reference]] as an efficiency optimization, but since they are immutable, the difference in PawScript is minimal, and only important for understanding optimization. They all contain values that are easily [[serialized]].

| Type | Example Values |
| ---- | ---- |
| [[string (type)]] | "Alice", "curiouser, and curiouser" |
| [[block (type)]] | (echo "Hello"; beep) |
| [[bytes (type)]] | A chunk of bytes containing binary data |

# Complex Types
> These types have metadata or context attached to them, and are not easily serializable.  Lists, in particular, may or may not be serializable, depending on if any of the values they contain are of non-serializable types.

| Type Name | Description |
| ---- | ---- |
| [[macro (type)]] | Stored Block of Code with a Captured Environment |
| [[command (type)]] | Allows Built-in or Host-Registered Commands to be used as Values |
| [[list (type)]] | A composite of any other types — unnamed values (positional) and/or as a key:value [[hash table]] |
| [[struct (type)]] | A binary data structure composed of named fields |
| [[structarray (type)]] | A binary array of structs |
| [[channel (type)]] | A communication channel, to the host environment, between fibers, etc. |
| [[file (type)]] | A reference to a random access read/write entity, typically a disk file |
| [[fiber (type)]] | A reference to a light-weight thread, used for for parallel processing |
