### PawScript Language Manual

# Comments

## Line Comments

```pawscipt
#!/usr/bin/env paw
# The line above this counts as a comment, but it is used by shells to know
# which program to use to launch the script.


# Anything after an "untouched" hash mark is considered a comment.
# Untouched means it isn't part of another identifier like #hashtag or thing#2

tag: #hashtag   # That hashtag is not a comment.
```

## Block Comments

```pawscript
#( There are also multi-line comments
   which can be safely nested.

   #(
      The parser tracks the comment level.
      And will not consider real code again
      unil the outermost comment is closed.
   )#

)#

echo #( they also function as mid-line comments )# "Hello, World!"

```