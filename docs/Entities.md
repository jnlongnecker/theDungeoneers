# Entity

An `entity` is anything meaningfully interactable. Things that are not meaningfully interactable, such as the ground, air, and water, are not `entities`.

## Object

An `object` is a non-living `entity` which is not `terrain`.

## Terrain

`Terrain` is a non-living `entity` of sufficient scale to be walked on. This does mean that some `objects` function as `terrain` to `creatures` small enough.

## Creature

A `creature` is a living `entity`.

## Creature Statistics

A `creature` has several `statistics` (or `stats`) that determine things about them.

### Strength

- Sets the `damage` with `power weapons`
- Improves the `encumberance weight`
- Gives equal `defense` when a shield is `equipped`

### Dexterity

- Sets the `damage` with `precision weapons`
- Gives equal `defense`

### Intelligence

- Sets the `damage` with `magic weapons`
- Gives equal `defense` when an orb is `equipped`

## Creature Resources

`Creatures` manage a few resources

### Focus

`Focus` is the amount of attention a `creature` is devoting towards an `aspect` during a `round`. More `focus` towards something results in better outcomes. More information about `focus` is found in the [Focus](./Focus.md) section.

### Health
