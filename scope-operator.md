### PawScript Language Manual
# Scope Operator (::)

> The **Scope Operator** is used to separate a [[Library Module|Library Modules]] name from the name of one of its [[items|Library Contents]].  In [[super command]] arguments, the Libary it refers to is determined by the definition of the particular super command in question.  In regular code, it refers to the [[Restricted Library]], but may also be used as a prefix to gain access to the [[Inherited Library]] instead, when they differ.

It is used to [[IMPORT]] specific items:
```
REMOVE #out          # Take my current #out object out of my namespace.
IMPORT ::io::#out    # Replace it with the #out object from the Inherited Library.

IMPORT printers::#lpr
print #lpr, "Bzzt, bzzt.  Ding."
```

It is used to summon specific items from the [[Inherited Library]] into the [[Restricted Library]]:
```
LIBRARY "allow os::exec"
```

It can also be used to call commands or macros:

```
io::echo "Hello from the RL version of echo."
::io::echo "Hello from the Inherited version, if it is different!"
```

It is currently not supported for object references.  If you want to access a Module's object, you have to [[IMPORT]] it.
