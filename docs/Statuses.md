# Statuses

A `status` is a lingering condition on an `entity`. They provide bonuses and penalties while they remain active. A `status` lasts for a certain number of `rounds` indicated by its `intensity`. At the start of every `round`, the `intensity` of all `statuses` are reduced by 1. Any `status` that reaches an `intensity` of 0 is immediately removed.

## Block

- Tags: `Status`

While you have `block`, each `intensity` reduces the `damage` you would take by your `armor` value. Any leftover `damage` when you reach 0 `intensity` is ignored.

## Conceal

- Tags: `Status`

You are unnoticed by `creatures` with less `observation` `intensity` than your `conceal` `intensity`. For each `intensity` you have above, all `rolls` involving that `creature` for you have one additional `focus` for free.