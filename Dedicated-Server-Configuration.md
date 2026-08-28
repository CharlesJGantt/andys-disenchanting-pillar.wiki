# Server Admins

Everything here applies to worlds you host — Bedrock Dedicated Server, or a panel host such as Aternos or Apex.

## Two things to know first

### 1. The resource pack is required, not cosmetic

The workstation interface is a custom UI supplied by the **resource pack**. If clients do not receive it, the pillar opens as a plain container often titled `Unknown`, and the add-on looks broken.

Set this in `server.properties`:

```text
texturepack-required=true
```

Confirm the resource pack is present in `resource_packs/` and listed in the world's `world_resource_packs.json`. Most panel hosts expose this as a "require resource pack" toggle.

This is the single most common cause of "it doesn't work on my server".

### 2. Gear-icon settings do not exist server-side

Minecraft's behavior-pack gear pages only appear in the client's world-creation screen. A world created **on a server** starts from the built-in defaults, which is expected, not a fault.

Use the commands below to change them, or build the world on a client with the settings you want and upload it.

## Commands

Run these from the server console **without** a leading slash, or in-game **with** `/` in front. Only operators and the server console can use them.

```text
scriptevent adp:list
scriptevent adp:set amethyst_cost 4
scriptevent adp:set mending 10
scriptevent adp:get maximum
scriptevent adp:status
scriptevent adp:reset
scriptevent adp:help
```

| Command | Purpose |
|---|---|
| `adp:list` | Every setting with its current value, default, and allowed range |
| `adp:get <setting>` | Show one setting |
| `adp:set <setting> <value>` | Change one setting; the rest are left alone |
| `adp:status` | How many settings differ from the defaults |
| `adp:reset` | Restore the gear-icon settings, or the built-in defaults on a server |
| `adp:help` | List the commands |
| `adp:admin` | Open the settings menu (in-game operators only) |

Settings are stored **in the world**, so they survive restarts and apply to every pillar and altar.

## Settings reference

| Setting | Range | Default |
|---|---:|---:|
| `common_base` | 0–10 | 1 |
| `uncommon_base` | 0–10 | 2 |
| `rare_base` | 0–10 | 3 |
| `very_rare_base` | 0–10 | 4 |
| `per_level` | 0–4 | 1 |
| `minimum` | 0–10 | 1 |
| `maximum` | 1–10 | 4 |
| `mending_extra_levels` | 0–100 | 5 |
| `curse_extra_levels` | 0–100 | 30 |
| `amethyst_cost` | 0–64 | 8 |

Names accept the obvious variations — `amethyst_cost`, `amethystCost`, `amethyst`, and `shards` all reach the same option.

Values outside a setting's range are **refused with an explanation** rather than silently changed to something else. If you set a `minimum` above the current `maximum`, the maximum is raised to match and you are told so.

## In-game operators

Operators can also sneak-interact with any workstation while not holding a dye to open the settings menu, or run `/scriptevent adp:admin`.

## Player commands

`/scriptevent adp:guide` gives any player a replacement CWES field guide. This one is **not** operator-gated — it is meant for everyone.

## Achievements

Hosting this add-on does not disable Achievements. See [Achievements](Achievements).
