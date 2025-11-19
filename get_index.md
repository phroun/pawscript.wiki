# [[strlist]]: get_index

Check to see if the second argument (needle) is found in the first argument (haystack), and returns its index if so, otherwise -1.

Both arguments can be strings, or both arguments can be lists.
If both arguments are lists, the items in the needle will be checked for within the haystack.

Sets [[Success Status]] and [[Formal Result]] of the index (0-based) if the haystack contains the needle, otherwise [[Failure Status]] and [[Formal Result]] of `-1`.