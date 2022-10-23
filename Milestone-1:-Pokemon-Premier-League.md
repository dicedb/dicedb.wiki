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
SET fight:1 { "__p1": "Pikachu", "__p2": "Raichu" }
LPUSH fights __fight:1
```

## Commands and Internals

To avoid data duplication, we would need to support References. We define convention according to which any key/attribute that starts with a double underscore `__` will be interpreted as a reference.

For example, pushing `__fight:1` in the list implies we are referencing the key `fight:1` in the list, although we are just storing the ID in the list.

The command we introduce is `LINSERTFRONT` to insert the element in the front of the list. The command takes two arguments `key` and the `member`. By executing this command, we would be inserting the `member` at the front of the list identified by key `key`.

```
LINSERTFRONT <key> <member>
```

## Flow

> specify the data flow and the commands fired to power this section
