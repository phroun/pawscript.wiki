### PawScript Language Manual
# Commands

## As a Statement

### Commands and Arguments

A command [[statement|statements]] consists of a command name, optionally followed by one or more [[comma]] separated [[arguments]].

```pov

commandName argument1, argument2, argument3

```

Note that there is no [[comma]] between the command name and the first argument.

## As a Type Value

You can turn a command into a value with the [[command_ref]] command.  It can then be passed as an argument to another macro or command, to be launched later.  This allows for a certain type of [[dynamic dispatch]].

## Types of Commands

### Built-In Commands

PawScript comes with around 140 built-in commands divided into 17 [[Library Modules]].

### Commands Provided by Host Application

A host application that embeds PawScript may register its own functions to turn them into PawScript commands.