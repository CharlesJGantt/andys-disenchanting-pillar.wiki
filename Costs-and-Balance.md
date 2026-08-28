# Costs

Every extraction consumes **1 ordinary book**, **8 Amethyst Shards**, and an **XP level cost** based on the enchantment. All of these are configurable — see [Dedicated Server Configuration](Dedicated-Server-Configuration) or use the operator menu.

The XP figures are player **levels**, not raw XP points.

## Defaults

| Setting | Default |
|---|---:|
| Common base | 1 level |
| Uncommon base | 2 levels |
| Rare base | 3 levels |
| Very rare base | 4 levels |
| Each enchantment level above I | +1 level |
| Normal minimum | 1 level |
| Normal maximum | 4 levels |
| Mending surcharge | +5 levels |
| Curse surcharge | +30 levels |
| Amethyst Shards | 8 shards |
| Ordinary books | 1 book |

## Normal XP cost by rarity and level

| Rarity | I | II | III | IV | V+ |
|---|---:|---:|---:|---:|---:|
| Common | 1 | 2 | 3 | 4 | 4 |
| Uncommon | 2 | 3 | 4 | 4 | 4 |
| Rare | 3 | 4 | 4 | 4 | 4 |
| Very rare | 4 | 4 | 4 | 4 | 4 |

The normal cost is capped at 4 levels. Mending and curse surcharges are added **after** that cap, which is why they are so much higher.

## Examples

| Enchantment | Final XP cost | Other resources |
|---|---:|---|
| Efficiency I | 1 level | 1 book + 8 shards |
| Efficiency V | 4 levels | 1 book + 8 shards |
| Unbreaking II | 3 levels | 1 book + 8 shards |
| Fortune III | 4 levels | 1 book + 8 shards |
| Silk Touch I | 4 levels | 1 book + 8 shards |
| Mending I | 9 levels | 1 book + 8 shards |
| Curse of Binding I | 34 levels | 1 book + 8 shards |
| Curse of Vanishing I | 34 levels | 1 book + 8 shards |

Yes — curses **can** be removed. It is meant to be an expensive last resort rather than a routine cleanup.

Unknown or third-party enchantments are treated as Rare.

## Why it costs this much

The workstation keeps both the item *and* the enchantment, which sidesteps most of the risk and randomness of normal enchanting. Requiring an enchanting table in the recipe, plus a book, shards, and XP every time, keeps it a strong mid-game tool instead of an unlimited enchantment splitter.

If that balance is not right for your world, every value above can be changed.

## Reapplying an extracted enchantment

Use a normal anvil. The workstation clears the hidden vanilla "prior work" penalty from the source item, so moving enchantments around repeatedly does not spiral into "Too Expensive!".
