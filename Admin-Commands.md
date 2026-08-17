# Admin Commands

ValheimServerGuide adds six console commands: five for testing and moderation — `vsg_list`, `vsg_list_player`, `vsg_reset`, `vsg_reset_player`, `vsg_debug` — plus `vsg_refresh`, which **any player** can run. Open the F5 console to use them.

> **Requirement:** The five admin commands need `devcommands` enabled and admin rights. In single-player or as the host, you always qualify. On a dedicated server, you must be listed in `adminlist.txt`. `vsg_refresh` has no such requirement — see below.

---

## `vsg_list`

Lists all guidance IDs — which are configured, which have fired, and their scope and features.

```
vsg_list
```

**Output example:**

```
[VSG] Configured guidance IDs (3 total):
  first_bronze_sword   [fired] [player]
  world_eikthyr_fell   [global]
  swamp_tip            [discord] [cooldown]
```

Each ID is tagged with:

| Tag | Meaning |
|---|---|
| `[fired]` | This entry has already fired for the current character (`once: true` entries) |
| `[fired N/max]` | This entry uses `max_fires`; shows current count vs cap (these never appear in the Fired list above) |
| `[global]` | This is a global-scope entry |
| `[discord]` | This entry has an `announce.discord` configured |
| `[Complete ✓ (vN)]` | Chain entry — all steps done, at version N |

---

## `vsg_list_player`

Shows the full VSG guidance state of any **currently-online** player — the same breakdown as `vsg_list` (fired IDs, `max_fires` counters, chain progress, item-submit progress, goal-started flags) but for another character.

```
vsg_list_player <playerName>
```

Works from both listen-server hosts and remote admin clients; the target's client answers over an RPC round-trip, so the result appears asynchronously a moment after you run it.

---

## `vsg_reset`

Clears the fired state for one or all entries.

### Reset all player-scope entries

```
vsg_reset all
```

Clears all player-scope state for the **current character**:

- Every `once`-fired ID (`VSG.fired`)
- Every `max_fires` counter (`VSG.fc.*`) — **required** so capped entries like `player_death` tips can fire again
- All chain progress, NPC item-submit counts, kill counts, and item-acquired goal state
- HUD progress-panel pins (`VSG.trk`) — reset quests are no longer pinned
- Codex hidden-guide preferences (`VSG.hid`) — the guide list goes back to showing everything
- All in-memory cooldowns
- The raven display queue and dungeon-deferred raven queue
- Stale vanilla raven temp-texts for all VSG entries (so raven re-show isn't blocked by a leftover `Raven.m_tempTexts` entry)
- Vanilla `Player.m_shownTutorials` flags for all VSG raven entries

Global-scope state is untouched.

### Reset a specific entry

```
vsg_reset first_bronze_sword
```

Clears the fired state and cooldown for a single entry. The command auto-detects scope:

- **Player-scope ID** — cleared from the local character's own progress file ([Player Progress Storage](Player-Progress-Storage)). Only affects the admin running the command.
- **Global-scope ID** — must be run on the server/host. Removes the `VSG.<id>` global key from `ZoneSystem`. The entry can fire again for the entire world.

For a single-id reset, the following are also cleared for that entry:
- The `max_fires` counter (`VSG.fc.<id>`)
- Its HUD progress-panel pin (`VSG.trk`)
- Its Codex hidden flag (`VSG.hid`) — a reset quest must not stay invisible in the guide list
- Any pending raven queue entry or dungeon-deferred entry
- Any stale `RavenText` in the vanilla `Raven.m_tempTexts` list (so the raven can re-show without being blocked by a leftover from before the reset)
- The vanilla `Player.m_shownTutorials` seen-flag (for raven entries)

### Tab completion

Tab-complete on `vsg_reset` suggests `all` and all known guidance IDs from the current config.

---

## `vsg_reset_player`

Resets a specific **online** player's guidance state. Mirrors `vsg_reset` exactly (fired IDs, fire counters, chain state, submit/goal/kill progress, conversation nodes, HUD pins, raven flags) but targets another player's character instead of your own.

```
vsg_reset_player <playerName> [all | <id>]
```

The admin console receives a confirmation message once the target client executes the reset. Like `vsg_list_player`, it works from both hosts and remote admin clients and is re-verified server-side.

---

## `vsg_debug`

Dumps a diagnostic snapshot for your character to the console:

```
vsg_debug
```

- All entries currently **eligible to fire** (gates passing) right now.
- Which **progress storage** is in use — `server-side`, `local file`, or `character file (legacy fallback)`. See [Player Progress Storage](Player-Progress-Storage) for what each means; a `legacy fallback` here usually means the mod is missing or out of date server-side.
- Every `VSG.*` key in your progress store (fired set, counters, chain/submit/goal/node/pin state).
- How many **pre-migration leftovers** remain in your character file, if any (an unused backup — see [Player Progress Storage](Player-Progress-Storage)).
- The **last 10 fired** entry IDs this session (a session-only ring buffer — not persisted across relog).

Use it to confirm why an entry is or isn't firing and to verify that state cleared after a `vsg_reset`.

---

## `vsg_refresh` — available to every player

```
vsg_refresh
```

Rebuilds the Guide Codex and the Progress Panel and re-pulls the guide data from the server. This is the **only VSG command that is not admin-gated**, because it reads and writes no guidance state — a player whose Codex looks stale or half-drawn can repair it themselves without waiting for an admin.

What it does:

1. Asks the server to re-send its guide config (skipped in single-player or when hosting — you already own the YAML).
2. Re-pulls your character's server-side chain progress.
3. Destroys and rebuilds the Codex panel from scratch, reopening it if it was open.
4. Re-applies the Progress Panel's layout and repaints its rows.

Output:

```
vsg_refresh: rebuilt Codex + tracker (150 entries currently loaded).
vsg_refresh: requested a fresh config from the server — reopen the Codex in a moment if it still looks wrong.
```

The second line appears only when connected to a remote server. Steps 1 and 2 complete asynchronously, so the panels repaint a second time on their own when the data lands — you do not need to run the command twice.

**When to point a player at it:** their Codex is empty although other players see guides; the guide list looks stale after you hot-reloaded the server YAML; or the Codex was opened during a rough zone load and did not draw correctly. If `vsg_refresh` does not fix it, the problem is in the config or the entry's visibility gates — use `vsg_debug` next.

---

## Use Cases

**Testing a new entry:** After adding an entry to `guidance.yaml`, save the file (it hot-reloads), then run `vsg_reset <id>` to clear any old fired state so you can trigger it again.

**Resetting a player's quest:** If a player needs to restart a chain, run `vsg_reset <chain_id>` to clear the chain state. The player can then re-trigger step 1.

**World event reset (testing):** On the server/host, run `vsg_reset world_eikthyr_fell` to allow the global boss event to fire again.

**Fresh start for testing:** Run `vsg_reset all` to clear all your own fired states and replay guidance from the beginning.
