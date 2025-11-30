### PawScript Language Manual

# Super Command — IMPORT

## Manage your own Namespace

> The IMPORT [[super command]] copies a module or parts of a module from the [[Inherited Library]] into your local namespace.  It can also rename parts when they are imported one by one.

```
IMPORT "module"                  # copy all items from module into namespace
IMPORT "module::f1,f2,f3"        # copy individual items from module into namespace
IMPORT "module::f1,n2=f2,n3=f3"  # copy items and give new names to some
```
Once copied, you can call the imported commands or macros directly, without having to use the [[Scope Operator]] (::) each time.

-----
See also: [[REMOVE]]