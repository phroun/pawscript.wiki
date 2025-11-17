The `call` command is most useful for dynamic dispach.  If you have the name of the macro you want to call stored in a variable:

```pawscript
call {get handler}, argument_1, argument_2
```

The following two forms of have the same effect:

```pawscript
call "echo", "Hello, World"
```

```pawscript
echo "Hello, World"
```
