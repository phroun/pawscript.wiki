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

To add [[things|Library Contents]] into the [[Inherited Library]], you can [[include]] a [[PawScript Source Library]], or [[EXPORT]] them from a Macro.
 Doing this makes those items privately available to you.  If you wish to make these items available to child Restricted Environments that you spawn, such as macros or other included modules, you can use `LIBRARY "allow ..."`, described below.

## Manage the Restricted Library

### LIBRARY "allow ..."

> The `LIBRARY "allow ..."` [[super command]] adds a module (or parts of a module) into the [[Restricted Library]].

```
LIBRARY "allow *"                # Copy all items from all modules into the RL
LIBRARY "allow mymodule"         # Copy all items from a module into the RL
LIBRARY "allow mymodule::f1,f2   # Copy one or more items from a module into the RL
LIBRARY "allow newName=oldName"  # Copy all items from into a different module name in the RL
LIBRARY "allow new=old::f1,f2"   # Both of the above, at the same time
```

You may use these techniques to make more than one copy of the same module or module items
under different module names, or you can divide up several items from one module across
two or more different destination modules.

### LIBRARY "restrict ..."

> The `LIBRARY "restrict ..."` [[super command]] removes a module (or parts of a module) from the [[Restricted Library]].
```
LIBRARY "restrict *"               # Empty the Restricted Library
LIBRARY "restrict mymodule"        # Remove an entire module from the RL by its name in the RL
LIBRARY "restrict mymodule::f1,f2  # Remove one or more items from an RL module.
```