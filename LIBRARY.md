### PawScript Language Manual

# Super Command — LIBRARY

## Manage the Inherited Library

### LIBRARY "forget ..."

> The LIBRARY "forget ..." [[super command]] removes a module or parts of a module from the [[Inherited Library]] for the rest of the running [[environment]]'s life-cycle.

```
LIBRARY "forget mymodule"
```


## Manage the Restricted Library

### LIBRARY "allow ..."

> The `LIBRARY "allow ..."` [[super command]] adds a module (or parts of a module) into the [[Restricted Library]].

```
LIBRARY "allow mymodule"
```

### LIBRARY "restrict ..."

> The `LIBRARY "restrict ..."` [[super command]] removes a module (or parts of a module) from the [[Restricted Library]].
```
LIBRARY "restrict mymodule"
```
