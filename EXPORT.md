### PawScript Language Manual
# Super Command - EXPORT

> **EXPORT** is used to export local Commands, Macros, or Objects, into the current [[MODULE]] namespace.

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
