DiceDB supports a queue that could hold integers and provides a specific set of commands to operate on them. The standard operations available on the queue of integers are

1. `QINTINS` to insert an integer in the queue
2. `QINTREM` to remove an element from the queue from the head
3. `QINTLEN` to return the length of the queue
4. `QINTRANGE` to fetch a subset of elements from the queue starting at a specific index

## `QINTINS`

`QINTINS` command inserts the integer `e` at the end of the queue identified by the key `key`.

```
> QINTINS <key> <int>
```