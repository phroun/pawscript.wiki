### PawScript Language Manual
# Composite Data — list (type)

## Arrays

> What other languages refer to as an array, list, vector, buffer, sequence, or collection, PawScript implements with the **list type**.  Any positional arguments given to the [[list]] constructor become items in the list's internal ordered collection.

Indexed items can be retrieved with the 0-based [[Indexed Accessor]] or with the 1-based [[argv]] command.

Indexed items can be searched by value using the [[index]] command.

## Hash Tables

> What other languages refer to by a variety of names (map, dict, dictionary, key-value store, associative array, table, unordered map, or symbol table), PawScript implements within the **list type**.  Any named arguments given to the [[list]] constructor become keys in the list's internal unordered map.

The map within the **list type** operates at O(1) constant speed.  Items can be retrieved with the [[Named Accessor]].

It is true that lists also support an ordered sequence of unnamed items.  This makes the **list type** a unique data structure, allowing for powerful combinations.

It is possible to iterate over the named or unordered items independently from one another, see the [[for]] loop.

It is also possible to [[unpack|unpacking]] named and positional items at the same time.

## Immutability

PawScript uses functional-like semantics for all of its list manipulation commands.  Each operation returns a new list.  It is common practice to assign the new list to the same local variable as the previous operation, allowing the old list to drop out of scope and potentially be deallocated.

The availability of [[slices||slice]] and the [[pass-by-reference|by reference]] nature of these structures can allow for great efficiency in many cases.  If you are processing massive data, however, you should have a good understanding [[slice]] and [[compact]], to make sure you aren't leaving expensive backing arrays in memory by holding onto a slice when the original is no longer needed.