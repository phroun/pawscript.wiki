### PawScript Language Manual

# String Interpolation

> Any time a String Literal is specified in PawScript using double quotes, it has the ability to contain [[Brace Expressions|Brace Evaluation]] and a limited form of tilde and question mark expressions.

To prevent interpolation, you can escape the opening brace, [[tilde]], or [[question mark]] by prefixing it with a [[backslash]] (\\) character.

## Supported Tilde and Question Mark Expressions

- End with an optional semicolon.  If you want a literal semicolon after the expression, just put two semicolons.
- Does not support accessor notation.  If you want to use the [[Named Accessor]] or [[Indexed Accessor]], just enclose the tilde expression within a brace expression.
