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

