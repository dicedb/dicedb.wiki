# List of Integers

DiceDB supports list that could hold integers and provides a specific set of commands to operate on them. The standard operations available on the list of integers are

1. `LINTINSERT` to insert an integer in the list at a specific index
2. `LINTREMOVE` to remove an integer from the list present at a specific index
3. `LINTPUSH` to insert an integer in the list at the end of the list
4. `LINTPOP` to remove an element from the list from the end of the list

## `LINTINSERT`

`LINSERT` command inserts the element `e` at the specified `index` in the given list identified by `key`. If request, the elements will be shifted to create space for the new inserted element.

```
> LINSERT <key> <index> <member>
```

For example,

```
> LINSERT mylist 0 a
> LINSERT mylist 1 b
> LINSERT mylist 0 c
> GET mylist
0) c
1) a
2) b
```

