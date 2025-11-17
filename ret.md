The `ret` command stops a command sequence early, to escape out of a loop body or macro.

It accepts two optional arguments.

The first argument, if given, will be evaluated for [[truthiness]] to become the status.
You can omit the first argument while still giving a second argument by placing a comma after ret.

The second argument, if given, will become the formal result of the macro.  The same effect as running the set_result command.
