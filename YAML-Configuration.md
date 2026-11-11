# YAML Configuration

The guidance system is controlled by YAML files on the server, under:

```
BepInEx/config/ValheimServerGuide/
```

On first run the mod writes a starter `guidance.yaml` here. Edit and save — all connected clients receive the updated config within seconds, no restart needed.

## Multiple Files & Subfolders (v0.8.0+)

You are not limited to a single file. **Every `*.yaml` / `*.yml` file under the config folder — including in nested subfolders, at any depth — is merged into one configuration.** This lets you organise guidance by pack or topic:

```
BepInEx/config/ValheimServerGuide/
├── guidance.yaml
├── Companions/
│   └── lost-scrolls.yaml
└── Rankings/
    └── tournaments.yaml
```

Editing, adding, or deleting a file in any subfolder triggers the same live reload. A few rules to keep in mind:

- **`id`s must be unique across the whole tree.** A duplicate `id` in any file is dropped with an error in the server log (the first one wins).
- **Merge order is by file path relative to the config folder** (case-insensitive), so duplicate-id resolution and `tracker:`-section precedence are predictable.
- Only **one** file should define a `tracker:` section; if several do, the first (by that path order) wins and the rest are ignored with a warning.
- A single malformed file is logged and skipped without wiping out the others.

---

## File Structure

```yaml
tracker:          # optional — HUD tracker layout overrides
  ...

guidances:        # required — the list of guidance entries
  - id: ...
    ...
  - id: ...
    ...
```

---

## `tracker` Section (optional)

The `tracker` section overrides the BepInEx config for the HUD objective tracker. Values here win over `com.valheimserverguide.cfg` and apply live on YAML reload.

```yaml
tracker:
  enabled: true
  anchor: TopRight              # TopRight | TopLeft | BottomRight | BottomLeft
  hotkey: F10                   # UnityEngine.KeyCode name
  badge_enabled: true           # show badge when tracker panel is hidden
  offset_x: 46                  # pixels from the anchored corner (horizontal)
  offset_y: 320                 # pixels from the anchored corner (vertical)
  width: 210                    # panel width in pixels
  font_size: 15                 # base row font size
  auto_hide_delay: 5            # DEPRECATED/IGNORED (v0.6.0+) — panel no longer auto-hides
  fade_duration: 1              # DEPRECATED/IGNORED (v0.6.0+)
  highlight_duration: 3         # seconds an updated row stays gold
  completion_vfx_enabled: true  # spawn level-up VFX on the player when a chain completes
```

> The progress panel is **hidden by default** and only shows pinned quests. Chains pin themselves when they start (unless `auto_track: false`); anything else is pinned from the Codex (F3 → *Pin to Tracker*). Once a player drags the panel (while the inventory or ESC menu is open), their saved position overrides `anchor`/`offset_x`/`offset_y`. See [HUD Tracker & Codex](HUD-Tracker-and-Codex) for the full behaviour.

---

## Guidance Entry Fields

Every entry in `guidances` shares these common fields:

| Field | Type | Default | Description |
|---|---|---|---|
| `id` | string | **required** | Unique key. Used for fire tracking, `requires`/`stop_when`, and `vsg_reset`. |
| `title` | string | — | Human-readable title shown in the Codex and HUD tracker. |
| `category` | string | — | Group label used to organise entries in the Codex left panel. |
| `description` | string | — | What the player has to do, in a line or two. Shown under the row in the F10 tracker's Expand Full view and as its hover tooltip. Chain entries normally carry this per step; this is the fallback, and the only source for non-chain quests. |
| `trigger` | TriggerSpec | — | What causes this entry to fire. See [Trigger Types](Trigger-Types). |
| `display` | DisplaySpec | — | How the message is shown. See [Display Modes](Display-Modes). |
| `message` | string | — | Short text for single-entry (non-chain) guidance. Overrides `display.text`. |
| `once` | bool | `true` | Fire once per character (player scope) or once per world (global scope). |
| `cooldown` | float | `0` | Throttle in seconds. Alternative to `once`. |
| `scope` | string | `player` | `player` or `global`. See [Player vs Global Scope](Player-vs-Global-Scope). |
| `sound` | string | — | Optional vanilla SFX prefab name played when the entry fires. |
| `version` | int | `1` | Bump to re-show updated entries to players who already saw an older version. |
| `discord_on_complete` | bool | `false` | POST webhook when a chain completes. |
| `requires` | list | `[]` | Entry IDs that must have fired before this entry is eligible. |
| `stop_when` | list | `[]` | Entry IDs; this entry stops firing once any of these have fired. |
| `announce` | AnnounceSpec | — | Discord webhook message for this entry. |
| `rewards` | list | `[]` | Rewards granted when this entry fires. See [Reward System](Reward-System). |
| `steps` | list | — | Multi-step chain. When set, `trigger`/`display`/`once` on the parent are ignored. See [Guide Chains](Guide-Chains). |
| `conversation` | ConversationSpec | — | NPC conversation choices. Requires `display.mode: conversation`. See [NPC Conversations](NPC-Conversations). |

---

## `trigger` Fields

```yaml
trigger:
  type: craft           # trigger type string — see Trigger Types wiki page
  item: SwordBronze     # prefab name for craft/item_acquired/npc_item_submit
  creature: Troll       # prefab name for kill/boss_defeated
  piece: Stone_floor    # prefab name for build
  biome: AshLands       # biome name for biome trigger
  location: Vendor_BlackForest  # location prefab name for distance/location_entered
  radius: 50            # metres for distance trigger
  skill: Swords         # skill name for skill_level trigger
  level: 50             # threshold level for skill_level trigger
  npc: Haldor           # NPC prefab name for npc_interacted/npc_conversation/npc_item_submit
  count: 5              # npc_item_submit / item_acquired / kill: how many required (>1 = goal)
  consume: true         # for npc_item_submit: remove items from inventory
  share_progress: true  # for multi-count kill: credit nearby group members too
  goals:                # item_acquired only: require several items at once (see below)
    - { item: FineWood, count: 30 }
    - { item: Resin, count: 25 }
  station: piece_workbench  # crafting_table_used/cooking_used: optional station filter
  tag: home             # portal_used: optional portal tag filter
  game_time_fraction: 0.5   # time_of_day: 0.0 midnight, 0.5 noon
  window: 0.02          # time_of_day: ± tolerance (fraction of a day)
  day: 7                # day_number (int) OR day_of_week (e.g. Saturday)
  utc_hour: 20          # real_world_time
  utc_minute: 0         # real_world_time
  interval: "1800"      # for timed: seconds as a plain number, or "hourly"/"daily"
  entry: other_id       # for entry_finished: the entry that must complete
  caste: Rogue          # dvergr_recruited/dvergr_duel_won/dvergr_level_up: optional caste filter
  tier: 4               # dvergr_bounty_resolved/dvergr_bounty_valcoin: optional tier filter (1-5)
  damage_type: Fire     # for damage_type trigger
```

For an `item_acquired` trigger, `count > 1` requires N of a single item, while a
`goals:` list requires several different items simultaneously (it takes precedence over
`item`/`count`). The HUD tracker and Codex show a `current/goal` count — no progress bar.
Once collection begins the entry stays visible even if the items are later removed, and
completes only when every goal is currently satisfied. See [Trigger Types](Trigger-Types#item_acquired).

---

## `display` Fields

```yaml
display:
  mode: raven           # raven | message | chat | rune | intro | conversation | bubble
  topic: "My Topic"     # header text (Hugin popup title, rune/intro heading, conversation title)
  text: "Body text…"    # main message body; supports {playerName} {itemName} {creatureName} {biome}
  position: TopLeft     # for message mode: TopLeft | Center
  compendium: true      # raven mode: false = don't file a page in the vanilla Raven tab (0.18.0)
  npc_name: Haldor      # bubble mode: NPC to float the text above
  duration: 6           # bubble mode: seconds visible (default 6)
```

---

## `raven_compendium_remove` (optional, 0.18.0)

A top-level list of page titles to delete from every player's vanilla compendium **Raven tab**
(Tab key). Use it for pages filed by raven entries you deleted *before* 0.18.0 — since 0.18.0 a
deleted entry's page is removed automatically. Lists from every loaded YAML file are combined.

```yaml
raven_compendium_remove:
  - "Old Welcome"
  - "Stone Axe"
```

See [Display Modes → raven](Display-Modes#raven) for how the Raven tab is kept in step.

---

## `announce` Fields

```yaml
announce:
  discord: "**{playerName}** did the thing!"
  # Use "" (empty string) to use the DefaultTemplate from BepInEx config.
  # Supported tokens: {playerName}, {id}, {topic}, {text}
```

---

## Text Tokens

The following tokens are replaced with live values in `display.text`, `message`, and `announce.discord`:

| Token | Replaced with |
|---|---|
| `{playerName}` / `{player_name}` | The triggering player's display name — the two spellings are aliases |
| `{itemName}` | The item's display name (craft/pickup triggers) |
| `{creatureName}` | The creature's display name (kill triggers) |
| `{biome}` | The biome name (biome trigger) |

Tokens expand at fire time in **every** display mode, `raven` included — the raven's text is
re-rendered each time the entry fires, not baked in at config load.

> **Since 0.10.0:** a `highlight:` block colours chosen words or phrases inside any text — at
> the root of a file (server-wide), on an entry, or on a chain step. See
> [Guide Authoring Reference §5b](Guide-Authoring-Reference).

> **Since 0.9.1:** the player-name token also expands in the places that *re-read* your text
> later — the Guide Codex, the HUD tracker, NPC conversation headers and choice buttons, and
> `hover_text`. Previously those printed a literal `{playerName}`. Event-specific tokens
> (`{itemName}`, `{creatureName}`, …) still only resolve in the message shown when the entry
> fires, and are left as written elsewhere. See
> [Guide Authoring Reference §5](Guide-Authoring-Reference) for the full surface list.

---

## Complete Example

```yaml
tracker:
  anchor: TopRight
  hotkey: F10
  auto_hide_delay: 8

guidances:

  # Simple one-shot raven popup
  - id: first_axe
    title: "Woodcutter's Call"
    category: "Early Game"
    trigger:
      type: craft
      item: AxeStone
    display:
      mode: raven
      topic: "Stone Axe"
      text: "A crude edge, but it bites. Fell trees, gather wood."
    once: true

  # Recurring tip with stop condition
  - id: swamp_tip
    trigger:
      type: biome
      biome: Swamp
    display:
      mode: message
      position: TopLeft
      text: "Bring an antidote potion into the swamp."
    cooldown: 900
    stop_when: [crafted_antidote_potion]

  # Global event — fires for all players when Eikthyr dies
  - id: world_eikthyr_fell
    scope: global
    trigger:
      type: kill
      creature: Eikthyr
    display:
      mode: intro
      topic: "The Stag-King Falls"
      text: "Eikthyr is slain. The realm trembles."
    once: true
    announce:
      discord: "⚔️ **{playerName}** has slain **Eikthyr**!"

  # Multi-step quest chain with rewards
  - id: forge_bronze
    title: "The Bronze Age"
    category: "Progression"
    steps:
      - trigger: { type: kill, creature: Troll }
        message: "Collect Troll Hide from Troll corpses."
        progress_goal: 2
        progress_trigger: { type: item_acquired, item: TrollHide }
        progress_label: "Hides"
      - trigger: { type: craft, item: ArmorTrollLeatherChest }
        message: "Craft Troll Leather Armor at a workbench."
    rewards:
      - type: skill_exp
        skill: Swords
        amount: 500
      - type: buff
        effect: SE_Rested
        duration_override: 300

  # NPC conversation
  - id: haldor_greeting
    trigger:
      type: npc_conversation
      npc: Haldor
    display:
      mode: conversation
      topic: "Haldor"
      text: "Well met, traveler! I have rare goods from distant lands."
    conversation:
      choices:
        - text: "What do you sell?"
          goto: haldor_wares_info
        - text: "Nothing, thanks."
    once: false
    cooldown: 300
```
