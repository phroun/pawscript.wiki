# Formal Result

When we use the term **returns** in this documentation, we are referring to the concept of a [[Formal Result]].

This will originate as a value coming back from...

- a [[command]],
- a [[macro]] call,
- or from a [[brace expression]].

In PawScript, the **Formal Result** returned by any [[command invocation]] or [[macro call]] naturally flows forward from one [[statement]] to the next, where it may be retrieved by using the brace expression [[{get_result}|get_result]].  If a [[statement]] does not set its own result, a single result can persist for several commands.

Whichever result is current at the time when a macro's final statement has completed becomes the **Formal Result** returned by the Macro.  There are also a few ways for a macro to end early:  [[ret]], which accepts an optional argument to set as the Formal Result, and [[yield]] (See [[Coroutines]].)