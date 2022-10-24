DiceDB supports a queue that could hold integers and provides a specific set of commands to operate on them. The standard operations available on the queue of integers are

1. `QINTINS` to insert an integer in the queue
2. `QINTREM` to remove an element from the queue from the head
3. `QINTLEN` to return the length of the queue
4. `QINTRANGE` to fetch a subset of elements from the queue starting at a specific index

## `QINTINS`

`QINTINS` command inserts the integer `e` at the end of the queue identified by the key `key`.

```
> QINTINS <key> <int>
(integer) 1
```

## `QINTREM`

`QINTREM` command removes the integer `e` from the front of the queue identified by the key `key`.

```
> QINTREM <key>
(integer) <element>
```

If we try to remove an element from the empty queue, the engine returns `NULL`

## `QINTLEN`

`QINTLEN` returns the length of the queue identified by the key `key`.

```
> QINTLEN <key>
(integer) 72
```

If there is no queue with key `key`, the engine returns `0`.

## `QINTRANGE`

`QINTRANGE` helps in iterating over the queue identified by the key `key`. The parameters it requires are a number of elements `num` and the starting index `index`. If `num` is not provided, the command returns all the elements of the queue as a list of integers. If `index` not provided, the commands start iterating the queue from index `0`.

```
> QINTRANGE <key> <num> <index>
```

For example, say the queue is `mqueue = [10, 20, 30, 40, 50]`

```
> QINTRANGE mqueue
0) 10
1) 20
2) 30
3) 40
4) 50

> QINTRANGE mqueue 2
0) 10
1) 20

> QINTRANGE mqueue 3 1
0) 20
1) 30
2) 40
```

