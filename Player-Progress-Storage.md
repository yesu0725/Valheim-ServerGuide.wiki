# Player Progress Storage

Where each character's quest progress is kept, how it gets there, and what an admin needs to back
up or fix.

Nothing on this page affects how you write guides. No YAML field, trigger, display mode or command
behaves differently because of it.

---

## Where progress lives

Your server keeps one file per character:

```
BepInEx/config/ValheimServerGuide/PlayerProgress/
  Ulf_-8264718293746152.yml
  Astrid_44019283746152.yml
```

```yaml
# ValheimServerGuide — server-side quest progress for one character.
player_name: Ulf
character_id: -8264718293746152
migrated_from_character_file: true
migrated_at: 2026-08-17 10:00:00 UTC
last_saved: 2026-08-17 10:42:11 UTC
progress:
  VSG.cc.bogwitch_rite:0: '3'
  VSG.cp.valcoin_quest: '2'
  VSG.fired: eikthyr_lore,arrow_hint
  VSG.trk: valcoin_quest
```

Only `progress:` is read back into the game. Everything above it is there for you to read.

`character_id` is the character's real identity. The name in the filename is only for
readability — if a player renames their character, the mod finds their file by id and renames it to
match, so progress survives a rename. Progress is per **character**, not per account: two
characters on one Steam account keep separate quest logs.

You can hand-edit a file **while that character is offline**. While they are connected their
progress is held in memory and your edit will be overwritten on the next save.

> ### Back this folder up
> These files *are* your players' quest progress — they are not config you can regenerate. They sit
> under `config/`, which some mod managers rewrite when they update a mod. Set `ProgressPath` to an
> absolute path outside the config tree if you run a managed server.

### BepInEx config

Section `[PlayerProgress]` in `BepInEx/config/com.valheimserverguide.cfg`:

| Option | Default | Effect |
|---|---|---|
| `ProgressPath` | *(empty)* | Folder holding the per-character progress files. Empty means `<BepInEx>/config/ValheimServerGuide/PlayerProgress`. Set an absolute path to keep progress outside the config tree. Takes effect on restart. |

Only the authoritative process reads this — your dedicated server, a host in "host & play", or a
single-player session. It does nothing on a connecting client.

---

## Why it is on the server

Progress used to be stored inside each player's own character save (the `.fch` file on their PC).
That made it portable in the wrong direction:

1. A player joins your server and starts a quest chain.
2. They log off and play **single-player** with the same character.
3. Every quest they finish offline is written into their character file.
4. They rejoin your server — and the server sees those quests as already done.

Single-player is its own server, so it now writes to the player's *own* local progress folder.
Offline play can no longer reach yours.

---

## Migration from the old storage

Automatic, and exactly once per character.

The first time a character logs in after the update, whatever quest progress is still in their
character file is copied into a new server-side file, stamped `migrated_from_character_file: true`
with a timestamp. The server log says:

```
[progress] MIGRATION: 'Ulf' (character -8264718293746152) had 34 progress key(s) in their
character file — copied into the server store. This runs once; future logins read the server file.
```

Every later login finds the file and ignores the character file. **Nothing resets** — a player
halfway through a chain stays halfway through it. Each player only has to log in once.

The old keys are left in the character file untouched and are never read again. They are a
read-only backup: if you ever lose a progress file, deleting it lets the next login re-seed from
that backup. `vsg_debug` reports how many leftovers a character still carries.

Anything a player completes offline *after* the update goes to their own local folder, never to the
character file, so it can never be picked up by a migration.

---

## Version mismatch

Both the server and the player need this version for progress to be server-authoritative.

| Situation | What happens |
|---|---|
| Both updated | Normal. Progress is server-side. |
| Player updated, server not | After ~20 s the player's game falls back to character-file storage and logs a warning. Their quest log works; it just is not server-authoritative. |
| Server updated, player not | The player keeps using their character file. They migrate correctly whenever they do update. |

No case loses progress.

---

## Diagnosing a wrong quest state

`vsg_debug` leads with the storage mode in use. That is the first thing to check when a player
reports a quest in the wrong state:

| Reported mode | Meaning |
|---|---|
| `server-side (mirrored from server)` | Normal for a player on your server. |
| `local file (Ulf_-826…)` | Normal for the host, or for single-player. |
| `character file (legacy fallback — server did not respond)` | The server did not answer. Usually means the mod is missing or out of date **server-side**. |
| `not bound yet (waiting for server)` | Still joining. Quests deliberately do not fire in this state. |

`vsg_list_player <name>` reports the same mode for another connected player.

`vsg_refresh` re-pulls both the config and the progress file, and does not discard changes made in
the same moment.

`vsg_reset` and `vsg_reset_player` work exactly as before; their deletions flow to the server file
like any other change.

### Quests do not fire for a few seconds after joining

That is deliberate. Until the progress file has arrived, the mod cannot tell what a player has
already done — firing then would re-run every `once:` entry they had ever completed. Anything that
only happens on spawn (a `first_login` entry, item-collection goals seeded from the inventory) is
re-checked the moment progress lands, so nothing is skipped.

---

## Housekeeping

- **A deleted character** leaves an orphaned progress file — the server has no way to know the
  character is gone. Harmless; delete it by hand if the folder gets untidy. A new character gets a
  new id and a new, empty file.
- **A wiped world** does not touch progress files. They live beside the config, keyed on character,
  so everyone keeps their quest history.
- **A corrupt file** is moved aside to `<file>.corrupt-<timestamp>` and a fresh store is started,
  with an error in the log. It is never silently ignored.
- Files are written atomically, at most every 3 seconds, plus immediately when a player
  disconnects, logs out, or the server shuts down.

---

## Related

- [Player vs Global Scope](Player-vs-Global-Scope) — what is stored per character vs per world.
- [Admin Commands](Admin-Commands) — `vsg_debug`, `vsg_reset`, `vsg_refresh`.
