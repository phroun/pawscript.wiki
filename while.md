The `while` command takes two arguments.

The first is a condition block, and the second is a block to execute if the condition block has [[Success Status]].

After the second block executes, the condition block is evaluated again to determine whether to continue looping.

Note that for non-infinite looping, the condition block must be an actual block in parenthesis, so that it can be re-evaluated on each iteration.  If an expression is given in braces instead, it will evaluate only once, before the while command is executed.
