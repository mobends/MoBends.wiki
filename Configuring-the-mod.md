Here's a guideline as to how Mo' Bends can be configured.

# Client configuration
The config can be changed in game through the Forge "Mod Config" menu.
It can also be directly changed in the config file: `(...)/.minecraft/config/mobends.cfg`.

## Enable/disable animated entities
You can disable animations for whole entities at a time.
(Right now, toggling specific animations is not supported).

Example:
```json
animated {
    B:"mobends-minecraft:skeleton"=true
    B:"mobends-minecraft:spider"=true
    B:"mobends-minecraft:squid"=true
    B:"mobends-minecraft:wolf"=true
    B:"mobends-minecraft:zombie"=true
    B:"mobends-minecraft:zombie_pigman"=true
    B:mobends-player=true
}
```

## General configuration

| Property key | Values | Default | Description
| --- | --- | --- | ---
| performSpinAttack | true/false | true | Should the spin attack be part of the combo.
| showArrowTrails | true/false | true | Should arrows be followed by trails.
| showSwordTrails | true/false | true | Should swords be followed by trails during attacks.
| weaponItems | WildcardResourceLocation | empty list | Which items should get recognised as weapons.
| toolItems | WildcardResourceLocation | empty list | Which items should get recognised as tools.

### WildcardResourceLocation
This can be either a simple string equal to an item id (e.g. `minecraft:apple`), or a wildcard pattern
which could potentially target multiple items (e.g. `minecraft:*sword`, matching all vanilla items whose ids end with `sword`).

The syntax of WildcardResourceLocation is similiar to a regular ResourceLocation: `domain:path`, where `domain` is replaced with the mod the item comes from, and `path` is the "name" of the item. Both components are **case-sensitive**, so the items `Sword`, `sword` and `SWORD` aren't equal to each other.

Both the `domain` and `path` are strings which can have the following structure:
- `pattern` - matches the contents of 'pattern' exactly.
- `*pattern` - matches any string that ends with the contents of 'pattern'
  - (e.g. `*sword` -> `iron_sword`, `diamond_sword`, ...).
- `pattern*` - matches any string that starts with the contents of 'pattern'
  - (e.g. `sword*` -> `sword_flaming`, `sword_broken`, ...).
- `*pattern*` - matches any string that contains the contents of 'pattern'
  - (e.g. `*iron*` -> `iron_sword`, `iron_boots`, `iron_ingot`, `molten_item`, ...).

# Server configuration
Mo' Bends can be put on the server-side to unlock additional configuration.

| Property key | Values | Default | Description
| --- | --- | --- | ---
| modelScalingAllowed | true/false | true | Does the server allow scaling of the player model more than the normal size?
| bendsPacksAllowed | true/false | true | Does the server allow the use of bends packs?
| movementLimited | true/false | true | Does the server limit excessive bends pack transformation?

Example:
```json
server {
    B:bendsPacksAllowed=true
    B:modelScalingAllowed=false
    B:movementLimited=true
}
```