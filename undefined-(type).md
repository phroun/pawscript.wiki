### PawScript Language Manual
# undefined (type)

> The undefined type barely exists.  If you assign this value to a local variable, the variable twinkles out of existence.  If you pass this value as an argument, the argument...

If you use the [[existence operator]] on an undefined value, the [[Formal Result]] is false.

When a command invocation is attempted, but the command (or macro) is not found, the result becomes undefined.

If you `{infer}` nothing, the result is undefined.

If you `{type}` nothing, an error is generated and the result is undefined.

If you `{type x}` a variable that doesn't exist, the result is undefined.

The literal symbol `undefined` is equal to undefined.

If a command or macro argument is omitted, it is undefined.

The `trim` family of commands default to removing nil and undefined items from the start and/or end of lists.

When repeat with a code block accumulates its results, undefined results get transformed into nil for storage.
