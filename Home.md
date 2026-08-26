# ValheimServerGuide Wiki

Welcome to the ValheimServerGuide documentation. Use the links below to navigate to the topic you need.

---

## Getting Started

- [Installation & Setup](Getting-Started) — How to install the mod, where the config file lives, and first-time setup.

## Authoring Guidance

- [YAML Configuration](YAML-Configuration) — The full YAML schema: file structure, all fields, and a complete example.
- [Trigger Types](Trigger-Types) — Every trigger type with examples: craft, kill (with counts), item collection, interaction triggers, time/day triggers, NPC, timed, and more.
- [Display Modes](Display-Modes) — How messages are shown: raven popups, toasts, chat, rune tablets, intro cinematics, and world-space NPC bubbles.
- [Firing Semantics](Firing-Semantics) — Controlling when entries fire: `once`, `cooldown`, `requires`, `stop_when`.
- [Guide Chains](Guide-Chains) — Multi-step quests with per-step triggers and progress counters.

## UI Features

- [HUD Tracker & Codex](HUD-Tracker-and-Codex) — The pinnable progress panel (F10) and the in-game guide browser (the **Quests** button on the inventory screen, or F3), which is drawn in the game's own inventory window — including scrolling the list and hiding guides you are finished with.
- [NPC Conversations](NPC-Conversations) — Shift+E dialogue panels, the multi-quest picker, multi-node dialogue trees, and hover-text overrides.

## Rewards & Progression

- [Reward System](Reward-System) — Items, skill XP/levels, buffs, plus map pins, recipes, creatures, keys, weather, teleport, and more.

## Server Features

- [Player vs Global Scope](Player-vs-Global-Scope) — Per-character vs world-wide events, and how they persist.
- [Player Progress Storage](Player-Progress-Storage) — Where each character's quest progress is saved, what to back up, migration from the old character-file storage, and diagnosing a wrong quest state.
- [Discord Integration](Discord-Integration) — Posting webhook messages when events occur.
- [Admin Commands](Admin-Commands) — `vsg_list`, `vsg_list_player`, `vsg_reset`, `vsg_reset_player`, and `vsg_debug` for testing and moderation.
