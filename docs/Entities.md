# Entity

An `entity` is anything meaningfully interactable. Things that are not meaningfully interactable, such as the ground, air, and water, are not `entities`.

## Object

An `object` is a non-living `entity` which is not `terrain`.

## Terrain

`Terrain` is a non-living `entity` of sufficient scale to be walked on. This does mean that some `objects` function as `terrain` to `creatures` small enough.

## Creature

A `creature` is a living `entity`.

## Creature Resources

`Creatures` manage a few resources 

### Stamina

`Stamina` is primarily used to resist `death`. If the `creature` reaches 0 `stamina` (0 is the lowest value possible), the `creature` dies. However, `stamina` can also be utilized to push a `creature` beyond their normal limits. Certain `actions` require `stamina` to be used instead of `focus`; in these instances the `stamina` comes from the `creature` that is using the `action`.

### Armor

`Armor` is used to negate an instance of `damage`. Whenever you suffer `damage`, choose whether or not you wish to use `armor`. If you do, you remove a point of `armor` and negate the `damage`. Otherwise, you take the `damage`.

