This is a design document for the commands that will power our [Milestone 1: Pokemon Premier League](https://github.com/DiceDB/dice/discussions/46)

![Pokemon Premier League](https://user-images.githubusercontent.com/4745789/197032469-ef2d5a45-ecb6-498c-be6f-99f3d80b415e.png)

# Storing the Pokemons

To build the Pokemon Premier League, we will need to parse the dataset and extract the pokemon details and dump them in Dice DB as a regular KV entry. The key will be the

1. small-cased pokemon name
2. pokemon-id

> todo: evaluate the uniqueness of the pokemon names in the dataset.

```py
for pokemon in pokemon.csv:
    SET pokemon:<pokemon.id> -> { "name": "", "hit": 100, "defense": 120 }
```

# Recent Fights

## Data Model

Fights will be modeled as a list that holds the fight IDs. It is the user's responsibility to provide the fight ID and the detail.

```
> SET fight:1 "Pikachu vs Raichu"
> LINSERT fights 0 __fight:1
```

## Commands and Internals

To avoid data duplication, we support convention-based **References**. Any key/attribute that starts with a double underscore `__` will be interpreted as a reference to a global key in our store.

For example, pushing `__fight:1` in the list implies we are referencing the key `fight:1` in the list, although we are just storing the ID in the list.

The command we introduce is `LINSERT` to insert the element at a specified index in the list. The command takes three arguments `key`, the `index`, and the `member`. By executing this command, we would be inserting the `member` in the list identified by key `key` at the specified `index`.

```
LINSERT <key> <index> <member>
```

