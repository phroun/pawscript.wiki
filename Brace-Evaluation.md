### PawScript Language Manual
# Brace Expression Evaluation

> When a statement is executed, any top-level braces are first executed as independent blocks of code, and the [[Formal Result]] of the Brace Evaluation is substituted in place of the Brace Expression in the command.

**Example**
```rpy
macro greedo(
   echo "Mamoo lu!"
   ret $1
)

macro quickdraw(
   echo "$1 shot first."
   ret {upper $1}          # The brace expression happens before the ret
)

greedo {quickdraw "Han"}   # The brace expression happens first
~> print
```
