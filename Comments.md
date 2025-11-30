### PawScript Language Manual

# Comments

## Block Comments

```pawscript
#( PawScript supports multi-line comments
   which can be safely nested.

   #(
      The parser tracks the comment level.
      And will not consider real code again
      until the outermost comment is closed.
   )#

  This is still within the outer comment.

)#

echo #( they also function as mid-line comments )# "Hello, World!"

```

## Line Comments / End-of-Line Comments

```pawscipt

# Anything after an "untouched" hash mark is considered a comment.
# Untouched means it isn't part of another identifier like #hashtag or thing#2

tag: #hashtag   # That hashtag is not a comment.
```

## Exception for Shebang

If a line starts with "#!" it is also a comment:

```
#!/usr/bin/env paw
# The line above this counts as a comment, but it is used by shells to know
# which program to use to launch the script.
```
