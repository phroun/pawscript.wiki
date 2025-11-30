### PawScript Language Manual
# PawScript Source Libraries - *.lib.paw

> A **Source Library** is a library written in PawScript, containing [[EXPORT]]s in one or more [[MODULE]] namespaces, that can be [[include]]d by another [[PawScript Program]] or **Source Library**.

#### Example — *"example.lib.paw"*

```rpy example.lib.paw
MODULE example

macro greet(
  echo "Hello, $1"
)

EXPORT greet
```

#### Usage:

```rpy

include (example), "example.lib.paw"
IMPORT example

example::greet
```
