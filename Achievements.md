# Achievements

**Yes — this add-on is achievement-friendly.** A world using it keeps Achievements enabled.

Minecraft switches Achievements off for a world when certain things are true. None of them apply here:

| Requirement | Status |
|---|---|
| Packs identify as an add-on with a current manifest format | Both packs do |
| No experimental gameplay toggles required | None required |
| No Beta APIs | Stable scripting API only |
| No cheats or operator permission for normal play | Never required |

Operator permission is only involved in the optional cost-settings menu and the [server commands](Dedicated-Server-Configuration). Neither is part of using a workstation, and neither is needed to play.

## Important caveat

Anything *else* that disables Achievements still disables them. If you:

- turn on cheats,
- enable an experimental toggle for any reason, or
- install another pack that requires an experiment,

Achievements switch off for that world — that is Minecraft's behaviour, and no add-on can override it.

If Achievements are off in a world using this add-on, one of the above is the cause. Check the world settings first.
