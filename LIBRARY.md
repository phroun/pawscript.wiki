### PawScript Language Manual

# Super Command — LIBRARY

## Manage the Inherited Library

### LIBRARY "forget ..."

> The LIBRARY "forget ..." [[super command]] removes a module or parts of a module from the [[Inherited Library]] for the rest of the running [[environment]]'s life-cycle.

```
LIBRARY "forget mymodule::cmd1,cmd2" # forget one or more items from of a module namespace
LIBRARY "forget mymodule"            # forget an entire module namespace
LIBRARY "forget *"                   # forget the entire contents of the Inherited Library,
                                     # ... probably not what you want to do!
```

To add [[things|Library Contents]] into the [[Inherited Library]], you can [[include]] a [[PawScript Library]], or EXPORT them from a Macro.
 Doing this makes those items privately available to you.  If you wish to make these items available to child Restricted Environments that you spawn, such as macros or other included modules, you can use `LIBRARY "allow ..."`, described below.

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
