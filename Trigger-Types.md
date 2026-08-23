# Trigger Types

Each guidance entry has a `trigger` block that defines what event causes it to fire.

```yaml
trigger:
  type: craft
  item: SwordBronze
```

---

## `craft`

Fires when the player crafts a specific item.

```yaml
trigger:
  type: craft
  item: SwordBronze       # prefab name of the crafted item
```

**Tip:** The `item` field uses the internal prefab name, not the display name. For example, `SwordBronze` not `Bronze Sword`. Check the [Valheim Item Database](https://valheim-modding.github.io/Jotunn/data/objects/item-list.html) for prefab names.

---

## `item_acquired`

Fires when the player picks up or receives a specific item.

```yaml
trigger:
  type: item_acquired
  item: TrollHide         # prefab name
```

This fires on any item gain — picking up from the ground, looting a chest, or receiving from a drop.

### Collection goal (`count > 1`)

Add `count` to require the player to accumulate a total quantity before the entry fires:

```yaml
trigger:
  type: item_acquired
  item: Stone
  count: 20               # fires once the player's inventory holds ≥ 20 Stone
```

The HUD tracker shows a progress bar (`Stone: 12 / 20`) while the player collects. Progress is read directly from the player's inventory — **items already in the inventory count immediately** when the entry first becomes eligible (on login or config reload), so the player is never penalised for having gathered materials before the guide entry existed.

The entry fires and the bar completes as soon as the total reaches `count`. Crafted items count toward the goal as well as picked-up items.

**Wildcard support:** `item: Trophy*` matches any item whose prefab name starts with `Trophy`, letting you set collection goals across a whole category.

### Multiple item goals (`goals`)

Use a `goals:` list to require several **different** items at once. Each goal has its own `item` and `count`. The entry fires only when **every** goal is satisfied simultaneously; items may be gathered in any order, and crafted items count.

```yaml
trigger:
  type: item_acquired
  goals:
    - item: FineWood
      count: 30
    - item: BronzeNails
      count: 200
    - item: Resin
      count: 25
```

The HUD tracker row shows `N / M goals` (completed goals out of total); its hover tooltip and the Codex body list each item's `current/goal` breakdown. Once collection begins, the entry stays visible (and pinnable) even if the items are later removed — it is only marked complete when all goals are currently met. When `goals` is present it takes precedence over the single-item `item`/`count` fields.

---

## `kill`

Fires when the player gets credit for killing a specific creature.

```yaml
trigger:
  type: kill
  creature: Troll         # prefab name of the creature
```

Credit is assigned to the player who dealt the killing blow or was the attacker on death.

### Kill count (`count > 1`)

Add `count` to require several kills before the entry fires. Progress is stored per character and shown as a `current/goal` count in the HUD tracker (once the quest is pinned) and the Codex.

```yaml
trigger:
  type: kill
  creature: Neck
  count: 10               # fires after 10 Neck kills; omit (or 1) for any single kill
```

### Shared party progress (`share_progress`)

On a multi-count kill, set `share_progress: true` so each kill also credits nearby players' counters for the same entry — the whole party advances together instead of only the player who landed the blow.

```yaml
trigger:
  type: kill
  creature: Boar
  count: 5
  share_progress: true    # nearby group members get credit too
```

---

## `build`

Fires when the player places a specific building piece.

```yaml
trigger:
  type: build
  piece: Stone_floor      # prefab name of the piece
```

---

## `biome`

Fires when the player enters a specific biome. Checked every 2 seconds.

```yaml
trigger:
  type: biome
  biome: AshLands
```

**Valid biome names:** `Meadows`, `BlackForest`, `Swamp`, `Mountain`, `Plains`, `AshLands`, `DeepNorth`, `Ocean`, `Mistlands`

---

## `distance`

Fires when the player steps within `radius` metres of a named **vanilla** world location. Checked every 5 seconds. Fires at most once per location per character.

```yaml
trigger:
  type: distance
  location: Vendor_BlackForest    # ZoneSystem location prefab name
  radius: 50                      # metres (default 50 when omitted)
```

**Common location names:** `Vendor_BlackForest` (Haldor), `TrollCave02`, `Crypt2` (Burial Chambers), `VikingVillage`

Mod-added locations work too — the trigger detects spawned `Location` components directly, so anything that physically appears in the world can be matched (a trailing `*` wildcard is supported, same as `location_entered`).

**How to find the right name:** Enable `LogLevel = Debug` in `BepInEx/config/BepInEx.cfg`. Every location found in range is written to the log as `[distance] scene scan in range: 'PrefabName'`, showing the exact name to use.

### Range on a dedicated server

*(Behaviour corrected in 0.13.1 — before that, `distance` never fired at all for players on a dedicated server.)*

Valheim only builds its full list of world locations on the machine that generated the world, so a player connected to a dedicated server never receives it. The trigger therefore looks in three places:

| Source | Available to | Range |
|---|---|---|
| Locations spawned in the world around the player | everyone | the loaded zones around the character — well past the 50 m default |
| The world's full location list | single-player and listen-server hosts only | unlimited |
| Map-icon locations (boss altars, vendors, …) | everyone | unlimited |

The practical consequence: on a dedicated server, a large `radius:` on a location that has **no map icon** is still bounded by how much world the player has loaded, so it behaves as "when they get near enough for it to load". Boss altars, vendors and other map-icon locations honour any radius you set.

---

## `location_entered`

Fires the first time the player comes within 40 metres of a spawned location instance — vanilla or mod-added. Checked every 5 seconds. Fires at most once per location per character.

```yaml
trigger:
  type: location_entered
  location: "MWL_*"    # trailing * wildcard supported
```

Use a trailing `*` wildcard to match all locations from a mod pack with a shared prefix:

```yaml
trigger:
  type: location_entered
  location: "MWL_*"    # fires for any More World Locations AIO point of interest
```

**How to find the right prefix:** Enable `LogLevel = Debug` in `BepInEx/config/BepInEx.cfg`. When the player approaches a location, a `[location_entered] Scene scan in range: 'PrefabName'` line will appear in the BepInEx log, showing the exact name to use.

**Detection:** Scans `Location.s_allLocations` (all currently spawned Location components in the scene) as the primary source. This is reliable even for zones generated after login, where ZoneSystem's `m_placed` flag may not yet have been updated on the client. A secondary ZoneSystem pass catches any placed locations that lack a `Location` component.

---

## `skill_level`

Fires when the player's skill reaches or crosses a threshold level.

```yaml
trigger:
  type: skill_level
  skill: Swords
  level: 50
```

**Valid skill names:** `Swords`, `Knives`, `Clubs`, `Polearms`, `Spears`, `Blocking`, `Axes`, `Bows`, `Crossbows`, `Unarmed`, `Pickaxes`, `WoodCutting`, `Jump`, `Sneak`, `Run`, `Swim`, `ElementalMagic`, `BloodMagic`

**On-login catch-up:** On player login, the mod scans every configured `skill_level` threshold. Any threshold the player already meets that has not yet fired is raised in ascending level order. This means:
- A player who logs in with Swords at 75 will receive all `skill_level` entries for Swords ≤ 75 that have not already fired.
- For **chains**, all qualifying steps cascade automatically: step 1 fires first (advancing the chain), then step 2, and so on — no manual intervention needed.

---

## `discover_location`

Fires when the player uncovers a named location on the map.

```yaml
trigger:
  type: discover_location
  location: Vendor_BlackForest
```

---

## `damage_type`

Fires when the player takes damage of a specific type.

```yaml
trigger:
  type: damage_type
  damage_type: Fire
```

**Valid damage types:** `Fire`, `Frost`, `Lightning`, `Poison`, `Spirit`, `Blunt`, `Slash`, `Pierce`

---

## `npc_interacted`

Fires when the player presses E on a trader NPC (short press — opens the store).

```yaml
trigger:
  type: npc_interacted
  npc: Haldor             # prefab name, case-insensitive
```

**Supported NPCs:** `Haldor`, `Hildir`, `BogWitch` (any prefab with a `Trader` component)

---

## `npc_conversation`

Fires when the player holds E on a trader NPC for ≥ 0.5 seconds. Opens a dialogue panel instead of the store. Use with `display.mode: conversation`.

```yaml
trigger:
  type: npc_conversation
  npc: Haldor
```

The trader's hover tooltip gains a `[Shift + E] Quest` hint when a matching entry is available. Shift + E opens the conversation; plain E still opens the store. See [NPC Conversations](NPC-Conversations) for the full panel setup.

---

## `npc_item_submit`

Fires when the player uses a specific item while interacting with a trader NPC — a classic quest turn-in.

```yaml
trigger:
  type: npc_item_submit
  npc: Haldor
  item: TrollTrophy       # prefab name of the item to submit
  count: 3                # how many are required (default 1)
  consume: true           # remove the items from inventory (default true)
```

When `count > 1`, the entry shows a progress bar in the HUD tracker and Codex until all items are submitted. Items are consumed incrementally — the player can hand them in across multiple interactions.

---

## `boss_defeated`

Fires when a specific boss is killed anywhere in the world.

```yaml
trigger:
  type: boss_defeated
  creature: Eikthyr       # boss prefab name
```

**Boss prefab names:** `Eikthyr`, `gd_king` (The Elder), `Bonemass`, `Dragon` (Moder), `GoblinKing` (Yagluth), `SeekerQueen`, `Fader`

---

## `first_login`

Fires the first time a player ever logs into this world.

```yaml
trigger:
  type: first_login
```

No additional fields required. Combine with `once: true` (the default) to fire exactly once per character per world.

---

## `player_death`

Fires when the local player dies.

```yaml
trigger:
  type: player_death
```

Useful for sympathy messages, tips about the death mechanic, or penalty/recovery guidance.

---

## `chest_opened`

Fires when the player opens a specific type of chest.

```yaml
trigger:
  type: chest_opened
  item: piece_chest_wood    # container prefab name
```

**Common container prefabs:** `piece_chest_wood`, `piece_chest`, `piece_chest_blackmetal`, `TreasureChest_forestcrypt`

---

## Interaction Triggers

These fire when the player interacts with a specific world object. Each takes an optional filter field; omit the filter to match **any** object of that kind.

### `crafting_table_used`

Fires when the player uses a crafting station (Workbench, Forge, etc.).

```yaml
trigger:
  type: crafting_table_used
  station: piece_workbench   # optional prefab filter; omit for any station
```

### `cooking_used`

Fires when the player uses a cooking station or fireplace (Cooking Station, Cauldron, Fireplace).

```yaml
trigger:
  type: cooking_used
  station: piece_cookingstation   # optional prefab filter; omit for any
```

### `portal_used`

Fires when the player uses a teleport portal.

```yaml
trigger:
  type: portal_used
  tag: home                  # optional portal tag filter; omit for any portal
```

### `ward_activated`

Fires when the player interacts with a ward / private-area guard stone.

```yaml
trigger:
  type: ward_activated
```

### `tamed_creature`

Fires when a creature the player owns becomes tamed.

```yaml
trigger:
  type: tamed_creature
  creature: Lox              # optional prefab filter; omit for any creature
```

### `sign_read`

Fires when the player interacts with a sign.

```yaml
trigger:
  type: sign_read
```

### `tombstone_picked`

Fires when the player retrieves their tombstone (death loot).

```yaml
trigger:
  type: tombstone_picked
```

### `ship_sailed`

Fires once the player is sailing a moving ship.

```yaml
trigger:
  type: ship_sailed
```

---

## Time & Day Triggers

A background coroutine polls on a short tick and fires these when the in-game or real-world clock matches. Combine with `once: true` for a one-shot, or leave repeatable with a `cooldown` to fire each matching day.

> **Limitation:** Time triggers work only on **individual (non-chain) entries**, the same as `timed`. Step-level time triggers inside a chain never start a coroutine.

### `time_of_day`

Fires when the in-game time of day reaches a target fraction (`EnvMan.GetDayFraction`).

```yaml
trigger:
  type: time_of_day
  game_time_fraction: 0.0    # 0.0 = midnight, 0.25 = morning, 0.5 = noon
  window: 0.02               # ± tolerance as a fraction of a day (~29 in-game min)
```

### `day_number`

Fires on a specific in-game day (`EnvMan.GetDay`).

```yaml
trigger:
  type: day_number
  day: 7                     # the in-game day counter
```

### `real_world_time`

Fires at a specific real-world UTC time, daily.

```yaml
trigger:
  type: real_world_time
  utc_hour: 20
  utc_minute: 0              # fires at 20:00 UTC
```

### `day_of_week`

Fires on a real-world weekday.

```yaml
trigger:
  type: day_of_week
  day: Saturday              # weekday name
```

---

## `timed`

Fires on a repeating interval while the player is in the world.

```yaml
trigger:
  type: timed
  id: my_tip_id        # optional — dispatch subject; defaults to the entry's own id
  interval: "1800"     # seconds (1800 = 30 min), a suffixed duration ("30s", "15m", "2h", "1d"),
                       # or the keywords "hourly" (3600 s) / "daily" (86400 s)
```

`interval` accepts plain seconds, a suffixed duration (`30s`, `15m`, `2h`, `1d`), or the `hourly` / `daily` keywords. Anything else logs a warning and the entry is skipped. `id` is optional — it is the dispatch subject linking the timer to the entry, and defaults to the entry's own `id`, so you only need it when you want the two to differ.

**The first fire is one full interval after the config loads**, not immediately, and the interval resets each time the entry fires. Useful for periodic tips, reminders, or time-based events. Combine with `stop_when` to stop after a condition is met.

Scope decides which machine runs the timer:

| `scope` | Who runs it |
|---|---|
| `player` (default) | **Each client**, from the config the server pushes it. Gates (`requires`, `once`, `cooldown`) are evaluated per player. |
| `global` | The server/host, which broadcasts the fire to every client. |

Because player-scope timers run client-side, every player needs the mod installed and up to date for them to fire — a server-only update will not do.

> **Limitation:** `timed` only works on **individual (non-chain) entries**. Placing it inside a chain step (`steps:` list) silently does nothing — no coroutine is started for step-level triggers. To deliver a sequence of timed tips one after another, convert each step to its own standalone entry and use `requires: [previous_id]` to gate each one on the previous entry completing.

---

## `entry_finished`

Fires when another guidance entry completes (for single entries) or when its final chain step completes (for guide chains).

```yaml
trigger:
  type: entry_finished
  entry: forge_bronze_chain    # the entry ID to watch
```

Use this to chain reward entries, post-quest messages, or unlock follow-up quests automatically.

---

## Lost Scrolls II Integration Triggers

These triggers require the companion mod **Lost Scrolls II** to also be installed. ServerGuide does not raise them itself — Lost Scrolls II raises them through ServerGuide's public trigger API when its companion (Dvergr recruitment) events occur. Without Lost Scrolls II, entries using these types simply never fire.

The optional `caste:` filter accepts one of: `Rogue`, `FireMage`, `IceMage`, `SupportMage`. Omit `caste:` to match **any** caste.

### `dvergr_recruited`

Fires when a player frees (communes with) a corrupted Dvergr.

```yaml
trigger:
  type: dvergr_recruited
  caste: Rogue     # optional — omit to fire for any caste
```

### `dvergr_duel_won`

Fires when a player wins a Dvergr duel. The `caste:` filter matches the **winner's** caste.

```yaml
trigger:
  type: dvergr_duel_won
  caste: FireMage  # optional
```

### `dvergr_level_up`

Fires when a recruited Dvergr gains a level.

```yaml
trigger:
  type: dvergr_level_up
  caste: IceMage   # optional — omit to fire for any caste
  level: 5         # optional — omit (or 0) to fire on every level-up
```

Both filters are optional and combined with AND: with neither, the entry fires on every Dvergr level-up; with `caste` only, on every level-up of that caste; with `level` only, whenever any Dvergr reaches exactly that level.

### `dvergr_rank_changed`

Fires when a companion crosses into (or moves within) the top ranks of the server's 1v1 Duel Ladder. `caste:` filters on the companion's own caste (optional).

```yaml
trigger:
  type: dvergr_rank_changed
  caste: Rogue     # optional
```

Template tokens available: `{rank}`, `{rating}`, `{companionName}`, `{ownerName}`.

### `dvergr_rank_first`

Fires **only** when a companion reaches rank **#1** on the Duel Ladder — a genuine climb to the top, not just re-entering the top 3. Handy for a one-time "new champion" announcement without a rank filter.

```yaml
trigger:
  type: dvergr_rank_first
  caste: FireMage  # optional
```

Template tokens: `{rank}` (always `"1"`), `{rating}`, `{companionName}`, `{ownerName}`.

### `dvergr_party_duel_won`

Fires when a player's party of companions wins a team-vs-team duel. **No `caste:` filter** — party duels aren't caste-scoped.

```yaml
trigger:
  type: dvergr_party_duel_won
```

Template tokens: `{partyName}` (falls back to the owner's name if unnamed), `{winSize}`, `{opponentOwner}`, `{mvpCaste}`, `{ownerName}`.

### `dvergr_party_rank_changed`

Fires when a party crosses into (or moves within) the top ranks of the Party Ladder. No `caste:` filter.

```yaml
trigger:
  type: dvergr_party_rank_changed
```

Template tokens: `{rank}`, `{rating}`, `{partyName}`, `{ownerName}`.

### `dvergr_party_rank_first`

Fires only when a party reaches rank **#1** on the Party Ladder. No `caste:` filter.

```yaml
trigger:
  type: dvergr_party_rank_first
```

Template tokens: `{rank}` (always `"1"`), `{rating}`, `{partyName}`, `{ownerName}`.

### `dvergr_tournament_joined`

Fires when a player registers for a bracket tournament. `caste:` matches the caste entered for a 1v1 tournament, or the literal `"party"` for a party tournament (optional).

```yaml
trigger:
  type: dvergr_tournament_joined
```

### `dvergr_tournament_match`

Fires when a round's pairing is set, announced to both players.

```yaml
trigger:
  type: dvergr_tournament_match
```

Template tokens: `{round}`, `{opponent}`.

### `dvergr_tournament_won`

Fires for the tournament winner only.

```yaml
trigger:
  type: dvergr_tournament_won
```

Template tokens: `{mode}`, `{bracketSize}`.

### `dvergr_bounty_resolved`

Fires when a bounty contract is closed out. The optional `tier:` filter (1–5) lets one guidance entry per difficulty tier carry its own reward bundle; omit it (or use `0`) to match any tier.

```yaml
trigger:
  type: dvergr_bounty_resolved
  tier: 4          # optional — omit to match every tier
```

Template tokens: `{tier}`, `{tierName}`, `{method}`, `{bountyBiome}`.

> `{bountyBiome}` is a separate token rather than a reuse of `{biome}`: `{biome}` reports the biome the **player** is standing in, which is only incidentally where the bounty was.

### `dvergr_bounty_valcoin`

Same subject, `tier:` filter and tokens as `dvergr_bounty_resolved`, but fired **only when the Valcoin payout roll has already succeeded** — the chance is rolled before the event is raised, so an entry on this trigger needs no chance logic of its own.

```yaml
trigger:
  type: dvergr_bounty_valcoin
```

---

See **Guide-Authoring-Reference** for the complete `{token}` list, including which trigger types make each one available.
