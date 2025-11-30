# Formal Result

When we use the term **returns** in this documentation, we are referring to the concept of a Formal Result.

This can be a value coming back...

- from a [[command]],
- from a [[macro]] call,
- or from a [[brace expression]].

In PawScript, the **Formal Result** of any command or macro call flows forward from one command to the next, where it is available directly via [[{get_result}|get_result]].  If a command does not set its own result, a result can persist for several commands.

Whichever result is current at the time when a macro finishes executing its final command becomes the **Formal Result** returned by the Macro.
