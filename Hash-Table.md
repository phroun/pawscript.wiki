### PawScript Language Manual
# Hash Table (Data Structure)

> What other languages refer to by a variety of names (map, dict, dictionary, key-value store, associative array, table, unordered map, or symbol table), PawScript implements within the [[list (type)]].  Any named arguments given to the list constructor become keys in the list's internal unordered map.

The map within the [[list (type)]] operates at O(1) constant speed.  Items can be retrieved with the [[Named Accessor]].

It is true that lists also support an ordered sequence of unnamed items.  This makes the [[list (type)]] a unique data structure, allowing for powerful combinations.

It is possible to iterate over the named or unordered items independently from one another, see the [[for]] loop.

It is also possible to [[unpack|unpacking]] named and positional items at the same time.