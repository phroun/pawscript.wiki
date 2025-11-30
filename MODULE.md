### PawScript Language Manual
# Super Command - MODULE

> **MODULE** is used to declare the current namespace to be used for subsequent [[EXPORT]] commands.

#### Example — *"example.lib.paw"*

```rpy example.lib.paw
MODULE example

macro insult(
  echo "Why, $1... you spoony bard!"
)

macro greet(
  echo "Hello, $1"
)

EXPORT greet           # this becomes example::greet
MODULE advanced
EXPORT greet,insult    # these become advanced::greet and advanced::insult
```
