# Display Modes

The `display.mode` field controls how the guidance message appears to the player. All modes use vanilla Valheim UI — no custom assets or textures.

```yaml
display:
  mode: raven
  topic: "My Topic"
  text: "My message text."
```

---

## `raven`

Shows Hugin (the raven) flying in with a popup message — the same style used for vanilla tutorial hints.

```yaml
- id: first_axe_hint
  trigger:
    type: item_acquired
    item: AxeStone
  message: "Welcome, {player_name}! Stone is plentiful — craft tools at a workbench."
  display:
    mode: raven
    topic: "Stone Axe"
  once: true
```

**Best for:** First-time lore, progression hints, new-player guidance.

**Notes:**
- Raven popups respect the player's "Dismiss" click — they can close it early.
- `display.topic` becomes the popup's title.
- The mod's raven hints fire even when the player has disabled vanilla tutorials in game options. This is controlled by the `RavenEnabled` option in the BepInEx config (default on), independently of the vanilla "Tutorials Enabled" setting.
- **Text source:** Write the message in the top-level `message:` field (same as all other modes). Alternatively use `display.text`. `message:` takes priority if both are set.
- **Text tokens are supported** (`{player_name}`, `{biome}`, etc.). The text is updated with the rendered value each time the entry fires.
- **One at a time — automatically queued.** If multiple raven entries fire before the player has interacted with the current one, they are held in a FIFO queue. Each raven waits for the previous one to be acknowledged (or auto-dismissed by the raven) before appearing. No message is lost.
- **Dungeon deferral.** If a raven entry fires while the player is inside a dungeon or interior, it is held in a separate deferred queue. As soon as the player exits the interior, the deferred entries drain into the normal raven queue and show in order. The player will never miss a raven message because they were underground when it triggered.
- **Correctly re-shows after `vsg_reset`.** The vanilla raven system stores pending texts in a static list (`Raven.m_tempTexts`) and only evicts a text when `Player.HaveSeenTutorial` is true. Because `vsg_reset` clears that seen-flag so VSG owns repeat logic, we explicitly remove stale entries from that list before every re-show and on every reset path. This prevents the raven being silently blocked by a leftover text from a previous fire.

### The Raven tab (compendium) — 0.18.0

Reading a raven makes Valheim file its text as a page in the compendium's **Raven** tab (Tab key),
titled with the raven's `topic`. Vanilla only ever *adds* those pages, so before 0.18.0 an edited
raven kept its old page and a deleted one left its page behind for good. The mod now keeps the
pages it filed in step with the YAML, on every login and config reload:

| You change | The Raven tab |
|---|---|
| The entry's text | The page is rewritten |
| The entry's `topic` | The page moves to the new title |
| Delete the entry, or move it off `mode: raven` | The page is removed |
| `display.compendium: false` | The raven still shows, but files no page (and removes one it filed before) |

```yaml
- id: daily_reminder
  message: "Remember to repair your gear."
  display:
    mode: raven
    topic: "Reminder"
    compendium: false      # show the raven, keep it out of the Raven tab
```

Pages filed by older versions are picked up automatically while their entry still exists. For a
leftover whose entry you already deleted, name its title in a top-level
`raven_compendium_remove:` list (see [YAML Configuration](YAML-Configuration#raven_compendium_remove-optional-0180)).
Vanilla and other mods' Raven pages are never touched, and a character that plays on a second
server keeps the first server's pages.

---

## `message`

Shows a text notification via Valheim's `MessageHud` — the same system used for item pickups and server messages.

```yaml
display:
  mode: message
  position: TopLeft     # TopLeft | Center
  text: "Bring an antidote potion into the swamp."
```

**Best for:** Quick recurring tips, action feedback, reminders.

**Notes:**
- `position: TopLeft` is the small notification in the corner (like item pickup messages).
- `position: Center` is the large centered toast (like "You are well rested").
- Text tokens are supported and expanded live.
- `display.topic` is not used in message mode.

### Several quests, one centre message

Valheim's centre message holds exactly **one** string — writing a second in the same frame
replaces the first before it is ever drawn. That matters as soon as two quests share a trigger:
killing one Greyling while both *Thin the Wilds* and *Thin the Pack* are active used to show only
one of them advancing.

The mod now collects everything it wants to put there in a frame and shows it as **one message,
one line per quest**:

```
Thin the Wilds: 3/15
Thin the Pack: 7/20
```

This covers `kill` and `npc_item_submit` progress, `message` + `position: Center` entries, and the
`Received: …` reward summary — so a quest completing at the same moment another advances no longer
wipes out the other's feedback. Nothing to configure; it is automatic.

---

## `chat`

Adds a line to the chat panel, formatted with a distinct color so it reads apart from player chat.

```yaml
display:
  mode: chat
  text: "[Guide] The Black Forest is dangerous at night."
```

**Best for:** Verbose lore, tips that players may want to scroll back and re-read, server announcements.

**Notes:**
- The chat panel auto-opens when the message is added.
- Chat message color defaults to `#E0C078` (warm gold). Change it in the BepInEx config (`ChatColor`).
- `display.topic` is not used in chat mode.
- Text tokens are supported.

---

## `rune`

Shows a full-screen dark overlay with a centered, game-themed card: header, body, and an optional
bullet list. Rendered by a custom panel (not the vanilla runestone reading) so **every part of it
is configurable per entry** — fonts, colors, alignment, a bullet list, panel size, and fade
in/out.

```yaml
display:
  mode: rune
  topic: "Of Crows and Kings"
  text: "Long before the gods carved the realms, Hugin watched from the World Tree..."
```

With no `rune:` block, you get the game's own look: Valheim's **player-inventory window** — its
font, its carved wood frame, its orange heading over parchment body text, with the reading itself in
the darker interior box the game uses for long text — and a 0.35s fade in/out. Nothing is shipped
with the mod; it is read off the running game, and falls back to a plain dark panel if it cannot be.

> **Changed in 0.13.0:** the card used to have its own hand-picked greys and golds, which no longer
> matched the Codex. It now takes its font, colours and frame from the same place the Codex does, so
> opening one after the other looks like one mod. Text is a step larger to suit the game's serif
> face. **Any `rune:` value you set yourself still wins** — only the defaults moved.

> **Fixed in 0.12.0:** the **first** rune reading of each session ignored its `width:` and came out
> as a narrow column of text, while every later reading in the same session was correct. The width
> is clamped against the screen so an oversized value cannot push text off both edges, and that
> clamp was reading the screen size before the panel's canvas existed — so it collapsed to its
> 240-pixel floor. If you had raised `width:` to work around it, you can set it back to the width
> you actually want.

**Best for:** Lore reveals, milestone text, dramatic in-world reading moments, quick reference
pages (with a bullet list).

> **Scope note:** the custom panel only renders entries authored with `mode: rune` in
> ServerGuide's own YAML, fired through ServerGuide's dispatcher. Other mods can still call the
> vanilla `TextViewer.Style.Rune` reading directly for their own unrelated UI (e.g. Lost Scrolls
> II's Ranking Board / Tournament Board, opened by their own hotkeys) — that's ordinary Valheim
> UI, not a ServerGuide guidance entry, so it does not pick up the theming/fade described here.

**Notes:**
- Screen darkens while the panel is displayed; the whole card fades in and out.
- The player is placed in ghost mode (untargetable, like the vanilla `ghost` admin cheat) for the
  duration, so nothing can attack them mid-read.
- Ghost mode is restored once the panel finishes closing (click-through, Use/E, Escape, or an
  intro cinematic preempting it — the intro case closes instantly with no fade).
- `display.topic` is used as the header text (unless `rune.header` overrides it).
- Text tokens are supported everywhere, including inside `rune.items`.

### `display.rune` — full customization

All fields optional; unset falls back to the themed default. Colors are hex (`#RRGGBB` /
`#RRGGBBAA`, leading `#` optional). Font styles accept any combination of `Normal | Bold | Italic
| Underline | Uppercase | Strikethrough` (e.g. `"Bold Italic"`). Alignment is `Left | Center |
Right`.

| Field | Default | Purpose |
|---|---|---|
| `header` | `display.topic` | Header text override |
| `header_color` | vanilla orange | Header color |
| `header_font_size` | `22` | Header size |
| `header_style` | `Bold` | Header font style |
| `header_alignment` | `Center` | Header alignment |
| `body_color` | vanilla parchment | Body color |
| `body_font_size` | `16` | Body size |
| `body_style` | `Normal` | Body font style |
| `body_alignment` | `Left` | Body alignment |
| `items` | — | Bullet-list rows below the body (each templated + styled) |
| `bullet` | `•` | Row glyph (`""` = none) |
| `item_color` | vanilla parchment | List row color |
| `item_font_size` | `15` | List row size |
| `item_style` | `Normal` | List row font style |
| `background_color` | the vanilla wood frame | Panel fill — a value here replaces the frame with that flat colour |
| `accent_color` | vanilla divider | Header/body divider rule color |
| `width` | `620` | Panel width in pixels (clamped to 240–1200, and to the screen width less a small margin) |
| `fade_in` | `0.35` | Fade-in duration, seconds (`0` = instant) |
| `fade_out` | `0.35` | Fade-out duration, seconds (`0` = instant) |

**Fully customized example, with a bullet list:**

```yaml
display:
  mode: rune
  topic: "The Elder's Charge"
  text: "Heed these trials, {playerName}, and Valhalla awaits."
  rune:
    header_color: "#E6B34A"
    header_font_size: 30
    header_style: "Bold Uppercase"
    body_color: "#D8D2C2"
    body_style: "Italic"
    accent_color: "#8A6A2A"
    background_color: "#0F0C08F0"
    width: 680
    fade_in: 0.5
    fade_out: 0.5
    bullet: "◆"
    item_color: "#C8B87A"
    items:
      - "Slay the Elder in the Black Forest."
      - "Recover the swamp key from Bonemass."
      - "Return to the sacred stones."
```

---

## `intro`

Shows scrolling text over a fading screen in the style of Valheim's Valkyrie intro — the most dramatic option.

```yaml
display:
  mode: intro
  topic: "The Burning Shore"
  text: "Smoke rises where the world cracks. Tread carefully, traveler."
```

**Best for:** Story beats, world-event reveals, first-time biome entry cinematics.

**Notes:**
- The screen fades to black (configurable fade duration, default 3 seconds) before text appears.
- Music is pinned to the vanilla Valkyrie intro track for the display duration (configurable in BepInEx config via `IntroMusicName`). Music returns to normal after the duration elapses.
- **The player is fully frozen and invulnerable for the whole intro.** All input (movement, camera, attacks, item use, interactions, ESC menu) is blocked, and the player takes **no damage** — not just ghost-mode "untargetable", but true damage immunity so combat can't interrupt the cinematic.
- The intro stays on screen for `IntroDisplaySeconds` (default 15), then **fades out** and control returns. The player can skip early by pressing **Use (E) or Escape** after a ~1 second grace; skipping also fades the text out.
- `display.topic` is used as the heading above the text.
- Text tokens are supported.
- Timing/behaviour is controlled by `IntroFadeInDuration`, `IntroPreDelay`, `IntroDisplaySeconds`, `IntroFadeOutDuration`, `IntroMusicName`, and `IntroMusicDuration` in the BepInEx config.

---

## `conversation`

Opens a dialogue panel near the bottom of the screen with a title, body text, and clickable choice buttons.

```yaml
display:
  mode: conversation
  topic: "Haldor"
  text: "Well met, traveler! I have rare goods from distant lands."
```

**Best for:** NPC dialogue trees, quest acceptance/handoff, choice-driven interactions.

**Notes:**
- Always paired with `trigger.type: npc_conversation`.
- Requires a `conversation:` block in the entry to define the choice buttons.
- While the panel is open, player movement, attacks, inventory, camera, and the pause menu are all disabled.
- If no choices are defined, a default "Dismiss" button is shown.
- **Since 0.13.0** the panel is drawn in Valheim's **player-inventory window** — its font, its
  orange-on-parchment colours and its wood frame — and the choices use the game's own button art,
  including the real hover, pressed and disabled states. It matches the Codex and the `rune` card.
- **Choice buttons grow to fit their label.** A long option wraps onto a second line and the button
  gets taller to hold it with its padding intact, so no label is ever clipped. Up to three options
  share a row; past three it drops to two per row so each stays wide enough to read.
- Long body text scrolls once the panel would pass 82% of the screen height — nothing is truncated.
- See [NPC Conversations](NPC-Conversations) for full setup.

---

## `bubble`

Floats text in world-space above an NPC's head — like a speech bubble — without opening any panel or interrupting the player. Good for ambient flavour as the player walks past an NPC.

```yaml
display:
  mode: bubble
  npc_name: Haldor        # prefab name of the NPC to float the text above
  duration: 6             # seconds visible before fading (default 6)
  text: "Mind the trolls out east, friend."
```

**Best for:** ambient one-liners, reactions, non-blocking flavour text.

**Notes:**
- `npc_name` is matched against nearby NPCs — both creatures (`Character`) and trader NPCs (Haldor, Hildir, BogWitch), so it works for traders even though they aren't `Character`s.
- The bubble does not lock input — the player keeps moving and looking normally.
- Vanilla auto-generated trader bubbles are suppressed while a VSG bubble is showing so they don't overlap.

---

## Server Display Mode Assignment Rules

When authoring guides for a server modpack, every trigger type should map to a fixed
display mode. The rules below reflect the Hearthbound modpack convention and are
documented fully in `wiki/Guide-Authoring-Reference.md`.

### Rune triggers (action events — player actively did something)

Use `rune` for triggers that fire in response to a deliberate player action. The
full-screen presentation + ghost mode ensures the player stops and reads the text.

| Trigger type | Why rune |
|---|---|
| `craft` | Player just crafted something — brief pause is natural |
| `item_acquired` | Major pickup moment; lore/tip reinforces the discovery |
| `kill` | Kill confirmation; ghost mode prevents kill-stealing mid-read |
| `build` | Piece just placed; player is in build mode anyway |
| `chest_opened` | First container interaction — tutorial moment |
| `skill_level` | Level-up milestone — deserves drama |
| `timed` | Follow-up tips in a chain — must be dismissable so nothing goes unread |
| `boss_defeated` | Boss victory moment — most dramatic possible timing |

### Raven triggers (environmental / existential events)

Use `raven` for triggers that fire because of something *that happened to* the player
or because of a world state transition, not a deliberate action.

| Trigger type | Why raven |
|---|---|
| `first_login` | Welcome message; ambient delivery suits a new arrival |
| `player_death` | Post-death tip; raven appearing after respawn feels thematically correct |
| `biome` | Entering a biome for the first time — discovery moment |
| `distance` | Proximity alert — ambient warning, not an action |
| `discover_location` *(planned)* | Map discovery — world speaks to the player |

### Message / conversation triggers (NPC-based or minor contextual tips)

Use `message` or `conversation` for triggers tied to NPC interactions or minor tips
that should not interrupt gameplay.

| Trigger type | Recommended mode |
|---|---|
| `npc_interacted` | `message` (Center or TopLeft) |
| `npc_conversation` | `conversation` (holds E, choice panel) |
| `npc_item_submit` | `rune` (submission is a deliberate dramatic act) |
| `location_entered` | `message` (brief, non-blocking) |
| `equip` | `message` (fires on equip + load; rune would be too disruptive) |
| `entry_finished` | inherits from the entry being chained to |

### Quick reference table

| Trigger | Mode |
|---|---|
| craft, item_acquired, kill, build, chest_opened, skill_level, timed, boss_defeated | `rune` |
| first_login, player_death, biome, distance | `raven` |
| npc_interacted, equip, location_entered | `message` |
| npc_conversation | `conversation` |
| npc_item_submit | `rune` |

---

## Display Config (BepInEx)

These settings in `com.valheimserverguide.cfg` affect display behaviour:

| Config Key | Default | Description |
|---|---|---|
| `RavenEnabled` | `true` | Enable raven mode popups (independent of vanilla Tutorials setting) |
| `IntroMusicName` | `intro` | Music clip to play during intro mode |
| `IntroMusicDuration` | `60` | Seconds intro music stays pinned |
| `IntroFadeInDuration` | `3.0` | Screen fade duration before intro text appears |
| `IntroPreDelay` | `1.0` | Pause on black screen after fade, before text appears |
| `IntroDisplaySeconds` | `15` | Seconds the intro text stays on screen (frozen + invulnerable) before auto-fading out; skippable with Use/Escape (1–300) |
| `IntroFadeOutDuration` | `1.0` | Seconds to fade the intro text out on skip / timeout (0 = instant) |
| `ChatColor` | `#E0C078` | Hex color for chat-mode guidance messages |

---

## Text length and truncation (0.10.0)

**No display surface cuts your text off.** Panels the mod owns size themselves to their content
and scroll rather than clip.

| Mode | Behaviour with long text |
|---|---|
| `conversation` | The panel grows upward from a fixed point above the bottom edge, sized to the text. Past 82% of screen height the body scrolls instead of growing. Choice buttons wrap onto extra rows and grow to fit wrapped labels. |
| `rune` | Body and bullet list share a scroll view, capped at 86% of screen height. |
| `message` + `position: Center` | Word-wraps at 70% of screen width, and several simultaneous messages stack as separate lines rather than overwriting each other. (Vanilla's centre text is a single non-wrapping line, so before 0.10.0 a full sentence ran off both edges.) |
| `message` + `position: TopLeft` | Wraps instead of running off the screen edge; otherwise vanilla toast behaviour. |
| F10 tracker | Rows and descriptions wrap to as many lines as they need; the panel grows. Nothing is ellipsised. |
| Codex | Sidebar quest titles wrap onto a second line and the row grows to fit, the detail title band grows, and Upcoming Steps show each locked step in full. |
| `chat` | Wraps in the chat panel as normal. |
| `bubble` | Wraps above the NPC's head; grows extra lines. |
| `raven`, `intro` | **Fixed-size vanilla art — these do not grow.** Text is never dropped, but a long passage will spill past the parchment. If an entry needs more than a few sentences, use `rune` or `conversation`. |

Before 0.10.0 the conversation panel had a fixed four-line body with ellipsis overflow, so
anything past roughly 360 characters was silently discarded. If you shortened dialogue to fit,
you can put it back.

---

## Panel layering and the mouse

**Every panel the mod owns draws above the entire game interface.** The health/stamina bars, the
hotbar and the crosshair used to paint over them — Valheim's own interface elements do not share a
single stacking order, so a mod panel that clears one of them can still lose to the next. All of
ServerGuide's surfaces now sit at the top, in this order among themselves:

```
Progress Panel (F10)  →  conversation  →  rune  →  Codex (F3)  →  intro cinematic
```

Consequence worth knowing: they also draw over the pause menu. The Codex closes on ESC instead of
opening the menu, so in practice this only shows up if you open the menu with the Progress Panel on
screen.

### Crosshair

The crosshair and the hover-name text next to it are **hidden while the Codex, an NPC conversation,
a rune reading or the intro is on screen**. You have a free mouse cursor at that point, so a
centre-screen aiming reticle only sits in the middle of the text. Both come back the instant the
surface closes — nothing is toggled permanently, and no setting is involved.

### Mouse wheel

Every scrolling area in the mod — the Codex guide list, the Codex detail text, "Upcoming Steps", the
rune reading and the conversation body — scrolls with the wheel at a fixed distance per notch, and
can also be dragged.

While the **Codex** is open the wheel is reserved for it: it does not zoom the camera or cycle your
hotbar. The other panels leave the game's wheel behaviour alone.
