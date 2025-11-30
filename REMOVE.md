### PawScript Language Manual

# Super Command — REMOVE

## Manage your own Namespace

> The REMOVE [[super command]] removes [[Library Items|Library Contents]] from your local namespace.

```
REMOVE ALL             # Clear all items from namespace
REMOVE MY "f1,f2"      # Remove items by their local namespace name
REMOVE "module::f1"    # Remove items by their original name in RL
REMOVE "::module::f1"  # Remove items by their original Inherited name
REMOVE "module"        # Remove all items from RL module, can also use module::*
REMOVE "::module"      # Remove all items from Inherited module, or ::module::*
```

Note:  I think the "original" names are currently not being used properly, and ::prefix isn't implemented here.

-----
See also: [[IMPORT]]