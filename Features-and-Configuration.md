# Features and Configuration

## The interface

The workstation uses a real container-style screen, so dragging, shift-clicking, and controller navigation all work normally.

| Slot or area | What belongs there |
|---|---|
| **Item** | One enchanted tool, weapon, armor piece, or enchanted book |
| **Books** | Ordinary books; accepts a stack of up to 64 |
| **Amethyst Shards** | The shards used to pay the extraction cost |
| **Enchantments** | One selectable row per enchantment on the source item |
| **Output** | A preview of the enchanted book that will be created |

### The enchantment rows

Each row names an enchantment on your source item and shows what removing it costs. Four rows are visible at a time; if the item has more, blue arrow runes let you page through up to 15.

Selecting a row is **free and reversible**. The selected row turns green and its book appears in **Output** as a preview.

### The Output slot

Output holds a *preview*, not a finished item. Nothing is charged while it sits there. Taking it is what spends your XP levels, book, and shards and hands you the real enchanted book.

Change your mind by selecting a different row, or by simply closing the screen.

### Slot behavior

- The **Item** slot only accepts enchanted items. Shards or plain books shift-clicked in are routed to their own slot instead of getting stuck.
- Shift-clicking Amethyst Shards or books sends them to their dedicated slot.
- Closing the screen returns **Item** and **Output** to your inventory.
- **Books** and **Amethyst Shards** deliberately stay loaded between visits — they are bulk supplies. Take them out by hand, or break the workstation to recover everything.

## What survives an extraction

- The **enchanted book** holding the enchantment you chose.
- The **original item**, still holding every enchantment you did *not* choose.

One extraction removes one enchantment. Repeat with another book, more shards, and the newly shown XP cost.

If you disenchant an enchanted book and remove its last enchantment, the emptied book becomes an ordinary book.

## Reapplying an enchantment

Use a normal anvil. The workstation clears the hidden vanilla prior-work penalty on items it processes, so moving enchantments around repeatedly does not spiral into "Too Expensive!".

If an item picked up that penalty *before* it ever went through a workstation, normal vanilla anvil rules still apply to it.

## Rune dyeing

Hold any of the 16 normal dyes and interact with a pillar or altar. The carved runes change color, and the floating glyphs follow.

- One dye is consumed outside Creative mode.
- Both halves of a tall pillar recolor together.
- Re-dyeing to the current color does nothing and consumes nothing.

Only the runes and amethyst focus emit light, so the workstation sits comfortably in a build without washing it out. Rune color is cosmetic and never affects compatibility, costs, or power.

## Configuration

Costs can be set three ways:

1. **Behavior-pack gear icon** — before entering the world, on a client.
2. **In-game operator menu** — sneak-interact with a workstation while not holding dye, or run `/scriptevent adp:admin`.
3. **Server console or operator chat** — see [Dedicated Server Configuration](Dedicated-Server-Configuration).

| Setting | Range | Default |
|---|---:|---:|
| Common base | 0–10 | 1 level |
| Uncommon base | 0–10 | 2 levels |
| Rare base | 0–10 | 3 levels |
| Very rare base | 0–10 | 4 levels |
| Each enchantment level above I | 0–4 | +1 level |
| Normal minimum | 0–10 | 1 level |
| Normal maximum | 1–10 | 4 levels |
| Mending surcharge | 0–100 | +5 levels |
| Curse surcharge | 0–100 | +30 levels |
| Amethyst Shards per extraction | 0–64 | 8 shards |

Settings are stored per world and apply to every pillar and altar in it.

See [Costs and Balance](Costs-and-Balance) for what these produce in practice.
