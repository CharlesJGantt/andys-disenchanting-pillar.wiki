# Compatibility and Troubleshooting

## Compatibility

| Environment | Support |
|---|---|
| Minimum game version | Minecraft Bedrock Edition 1.26.30 |
| Achievements | **Remain enabled** — see [Achievements](Achievements) |
| Standard graphics | Yes |
| Vibrant Visuals | Yes; rune-only emissive rendering, no full-body glow or additive bloom |
| Single-player and local multiplayer | Yes |
| Realms | Yes, when the Realm supports the pack and Script API version |
| Dedicated Bedrock servers | Yes; see [Dedicated Server Configuration](Dedicated-Server-Configuration) |
| Console | Through a Realm only — consoles have no `.mcaddon` importer |
| Dimensions | Overworld, Nether, and End |
| Experiments | None required |
| Required external dependencies | None |
| Required resource pack | Included and **required**; it supplies the workstation interface |

### Limitations

- Only the first 15 enchantments on an item are listed.
- Third-party enchantments work when they can legally be stored on a vanilla enchanted book, and are priced as Rare unless added to the rarity table.
- Standard vanilla equipment and books are the primary compatibility target. Test unusual third-party items in a copied world first.
- Hidden item data not exposed by the stable Script API may not survive source reconstruction.

## Troubleshooting

### The pillar opens a plain container, or one titled `Unknown`

The resource pack is not reaching the client. Confirm **both** packs are active and at the **same version**. On a server, set `texturepack-required=true`.

If several versions are installed, activate only the newest matching behavior/resource pair, then fully leave and reopen the world.

### The recipe does not appear in the crafting table

- Confirm the behavior pack is active.
- Use a crafting table, not the 2×2 inventory grid.
- Check the pattern — the Enchanting Table sits in the center, Copper Ingots either side.
- The two body-material blocks must match each other.

### No enchantment rows appear

- The **Item** slot needs an item that actually has enchantments.
- Remove and reinsert the source item to refresh its rows.
- Only the first 15 enchantments are listed.

### The Output slot stays empty

Output only fills once you **select an enchantment row**. Placing an item alone does not fill it. Also confirm the enchantment can legally be stored on an enchanted book.

### I can't take the output book

You need a free inventory slot and the full cost available — the XP levels, one book in **Books**, and the shard cost in **Amethyst Shards**. The on-screen message names whichever is missing.

Reselect the enchantment if the source or workstation contents changed after the preview appeared.

### My item stayed in the workstation

Closing the screen returns the **Item** and **Output** slots to your inventory.

**Books and Amethyst Shards stay behind deliberately** — they are bulk supplies. Take them out by hand, or break the workstation to recover everything.

### Dyeing or the operator menu does nothing

- Dyeing needs one of the 16 normal dyes in hand.
- The settings menu needs **operator permission**, sneaking, and no dye in hand.
- On a server, use the console commands instead.

### Achievements are disabled in my world

Not caused by this add-on — see [Achievements](Achievements). Check whether cheats or an experimental toggle are enabled, or whether another installed pack requires an experiment.

### Reapplying an enchantment costs a fortune at the anvil

The workstation clears the hidden vanilla prior-work penalty on items it processes. An item that picked up that penalty *before* going through a workstation still follows normal vanilla anvil rules.

### The import fails

- Confirm the filename ends in `.mcaddon`, not `.zip`.
- Download again if the file may be incomplete.
- Close and reopen Minecraft Bedrock.
- Do not extract, rename, or recompress the package.

### After updating, something behaves oddly

Fully leave the world and reopen it. Confirm both packs are the same version and that older duplicate versions are not also active.
