This is a design document for the commands that will power our [Milestone 1: Pokemon Premier League](https://github.com/DiceDB/dice/discussions/46)

![Pokemon Premier League(2)](https://user-images.githubusercontent.com/4745789/197032469-ef2d5a45-ecb6-498c-be6f-99f3d80b415e.png)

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

> specify how the data will be stored or computed on the fly to power this section

## Commands

> specify the commands that will be used to power this section
> if the command is a new one, specify the syntax and internal details.

## Flow

> specify the data flow and the commands fired to power this section
