# HUD Tracker & Codex

## Progress Panel (HUD Tracker)

The progress panel is an on-screen widget that shows the quests a player has chosen to track, with their current progress. It does not show every active quest: only pinned ones. Since 0.17.0 a multi-step quest pins itself when it starts; everything else the player pins (or unpins) from the Codex.

### Pin model — how quests get on the panel

- The panel is **hidden by default**, even when the player has quests in progress.
- **Auto-pin (0.17.0):** a guide chain pins itself the moment its first step fires (or its first counter starts), and the panel opens to its titles view so the player sees it arrive. It happens once per chain, so a player who unpins it is never overruled. Opt a chain out with `auto_track: false`; a player opts out of all of it with `AutoPinNewQuests = false`. Single counted entries are never auto-pinned.
- To show a quest, open the **Codex (F3)**, select an in-progress quest, and click the **`[ ] Pin to Tracker`** pill. This pins the quest and **unhides the panel**. (The pill read `Show on Tracker  (click to pin)` before 0.12.0.)
- Only **in-progress, trackable** quests have the pill: guide chains, multi-count `kill` quests, multi-count `npc_item_submit` quests, and `item_acquired` count/goal quests. Finished quests and one-off tip entries have **no pill**.
- Pins are **persistent** per character — a pinned quest stays pinned across the play session and survives a relog (though the panel itself starts hidden each login until shown).
- When a pinned quest **completes**, it loses its pill in the Codex and automatically drops off the panel.

### Three views — F10 cycles

**F10 does not toggle; it cycles.** Each press moves to the next view and wraps around:

```
Collapsed  ──F10──▶  Expand Titles  ──F10──▶  Expand Full  ──F10──▶  Collapsed
```

| View | On screen |
|---|---|
| **Collapsed** | The badge only. |
| **Expand Titles** | Badge + `GUIDES` + one row per pinned quest (title and progress bar). |
| **Expand Full** | The same, plus each quest's description under its row. |

```
Collapsed                  Expand Titles              Expand Full
──────────────────         ──────────────────         ──────────────────────
Show Quests (2) [F10]      Show Desc [F10]            Hide Quests [F10]
drag to move (…)           drag to move (…)           drag to move (…)
                           GUIDES                     GUIDES
                           > Quest 1  [====] 1/4      > Quest 1  [====] 1/4
                           > Quest 2  [==] 1/2          Do this and go there.
                                                      > Quest 2  [==] 1/2
                                                        Go here and do that.
```

**Expand Full exists so objectives can be read without freeing the cursor** to hover a row. The hover tooltip therefore only appears in Expand Titles — in Expand Full the same text is already on screen.

- The badge label always names **what the next press will do**, so a player who has never touched F10 can read `Show Quests [F10]` and learn both that the key does something and what it does.
- Cycling never unpins anything — pinned quests stay "in" the panel while collapsed, and the badge shows how many.
- The view starts **Collapsed** each session. Pinning a quest in the Codex opens the panel to at least Expand Titles, but never pulls you out of Expand Full.
- The hotkey is configurable in the BepInEx config (`TrackerHotkey`) or in `guidance.yaml` under the `tracker:` section. The `[F10]` shown in the badge follows whatever you set.

### No input lock — moving and dragging

- While the panel is showing during normal play, it **does not freeze the player or show the cursor**. You can move, look, and attack as usual.
- The panel can be **dragged anywhere on screen** — grab either the panel or the badge above it. Because dragging needs a free cursor, you can only move it while the **inventory** or the **ESC menu** is open: open a menu, then click-drag to a new spot. The badge says so (`drag to move (with inventory open)`).
- The badge always travels with the panel, and the panel grows downward from wherever you dropped it.
- The dragged position is **saved per character** and reused on the next login.

### Hiding the tracker, and its text size (0.18.0)

- **Hide it:** open the Codex and click **`Tracker: On`** in its header to switch it to `Off`. The panel *and* its badge disappear, and F10 does nothing until you switch it back on from the same button. It is on by default, and the choice is saved per player (`TrackerVisible` in the BepInEx config). A player can only hide the tracker — if the server has turned it off (`tracker: enabled: false`), it stays off.
- **Text size:** the Codex header's `A-` / `A+` buttons resize the tracker along with the Codex (see [Settings in the Codex header](#settings-in-the-codex-header-0180)). The panel widens with its text, so titles do not wrap a word per line at large sizes.

### Rows, badge, and tooltips

- Shows up to **3 pinned quests** by default (`TrackerMaxVisible`). Additional pinned quests collapse into a `+N more — press [F3] for Codex` label.
- Counter / multi-count quests show a `current/goal` progress indicator. Long titles **wrap** onto as many lines as they need — nothing is ever cut off with an ellipsis.
- Descriptions come from the current step's `description:`, falling back to the entry-level `description:`. Non-chain quests (kill counts, item submits, collection goals) have no step, so the entry-level field is the only source — set it or those quests show no objective in Expand Full. For multi-goal `item_acquired` entries the line lists each item's progress (e.g. `FineWood: 18/30`).
- When a quest completes, the row flashes gold and a level-up VFX plays on the player.
- The badge sits directly above the panel and stays visible even when collapsed, showing the pinned count so the player knows there's something to open. Disable it with `badge_enabled: false`.

---

### Configuring the Panel

The panel can be configured in two places:

**1. BepInEx config** (`com.valheimserverguide.cfg`) — applies at startup:

| Config Key | Default | Description |
|---|---|---|
| `TrackerEnabled` | `true` | Show or hide the panel entirely |
| `TrackerPosition` | `TopRight` | Corner anchor (used until the player drags the panel) |
| `TrackerMaxVisible` | `3` | Max pinned quests shown before "+N more" |
| `TrackerHotkey` | `F10` | View-cycle hotkey |
| `TrackerBadgeEnabled` | `true` | Show corner badge |
| `TrackerVisible` | `true` | Player preference: show the tracker at all. Toggled in game from the Codex header. Never overridden by the YAML `tracker:` section |
| `AutoPinNewQuests` | `true` | Pin a guide chain to the panel when it starts (per player) |

**2. YAML `tracker:` section** — applies live on YAML reload (wins over BepInEx config):

```yaml
tracker:
  enabled: true
  anchor: TopRight              # TopRight | TopLeft | BottomRight | BottomLeft
  hotkey: F10
  badge_enabled: true
  offset_x: 46                  # pixels from corner, horizontal (until the player drags the panel)
  offset_y: 320                 # pixels from corner, vertical
  width: 210                    # panel width in pixels
  font_size: 15
  highlight_duration: 3         # seconds a newly updated row stays gold
  completion_vfx_enabled: true
```

> **Note:** `auto_hide_delay` and `fade_duration` are deprecated and ignored as of v0.6.0 — the panel no longer auto-hides or fades. It stays visible until the player cycles back to Collapsed (F10) or unpins every quest. Once a player drags the panel, their saved position overrides `anchor`/`offset_x`/`offset_y`.

Changes to the YAML `tracker:` section take effect immediately on save — no server restart or reconnect needed.

---

### Descriptions — the objective line

The same text serves two surfaces: it is printed under the row in **Expand Full**, and shown as a
hover tooltip in **Expand Titles**. Write it as *what the player has to do*.

**Chain entries** — put it on the step, so it changes as the chain advances:

```yaml
steps:
  - trigger: { type: kill, creature: Troll }
    message: "Hunt Trolls in the Black Forest."
    description: >
      Trolls roam the Black Forest at night.
      They drop Troll Hide and Troll Trophy on death.
      Bring a fire arrow bow for ranged advantage.
```

**Non-chain entries** — kill counts, item submits and collection goals have no step to carry it,
so use the **entry-level** `description:`. Without it those quests show a title and a progress bar
and never say what to do:

```yaml
- id: vc_daily_hunt_meadows
  title: "Thin the Wilds"
  trigger: { type: kill, creature: Greyling, count: 15 }
  description: "Cull 15 Greylings."
```

Long descriptions wrap onto as many lines as they need; hard line breaks in a YAML block scalar are
flattened to spaces so the panel stays tidy.

---

## Codex

The Codex is an in-game guide browser. It shows all guidance entries organised by category, with their titles, descriptions, and completion status.

### Opening the Codex

Two ways in:

- **The Quests button on your inventory screen.** Open your inventory and it sits along the top.
- **Press F3.** Press **F3** again or **Escape** to close it. The hotkey is configurable in the
  BepInEx config (`CodexKey`).

> **The button is new in 0.15.0.** Before that the Codex was hotkey-only, which meant a player who
> never read the server's config or wiki had no way to discover it existed. The button is built
> from the inventory's own Take All button, so it matches the game rather than looking bolted on,
> and it is rebuilt on every world load so it survives relogs and respawns.
>
> Running **Lost Scrolls II** as well? The Quests button parks itself directly under that mod's
> **Tournaments** button and follows that row wherever the server has nudged it, so the two mods
> read as one menu rather than two rows competing for the same corner.

**Moving the Quests button (0.18.0).** Click and drag it anywhere on the inventory screen. A plain
click still opens the Codex; letting go after a drag does not. The spot is saved per player
(`InventoryButtonPosition` in the BepInEx config) and reused on every login — clear that value to
put the button back in its default place.

**Hiding the Quests button (0.18.0).** Click **`Quests button: On`** in the Codex header (or set
`InventoryButtonEnabled = false`). F3 still opens the Codex, and the same header button brings the
inventory button back.

### Settings in the Codex header (0.18.0)

The top of the Codex window carries each player's own settings, next to **Close**:

```
Guide Codex            Text  A-  100%  A+   Tracker: On   Quests button: On   Close
```

| Control | What it does | Saved as (BepInEx config) |
|---|---|---|
| `A-` / `A+` | Text size in 10% steps, 60–200%. Applies to the Codex **and** the F10 tracker, live; the Codex stays on the guide you were reading. | `Codex → CodexFontScale` |
| `Tracker: On/Off` | Show or hide the F10 quest tracker. | `HudTracker → TrackerVisible` |
| `Quests button: On/Off` | Show or hide the inventory's Quests button. | `Codex → InventoryButtonEnabled` |

Every click saves immediately and survives a relog — no config editor or Configuration Manager
needed. The header buttons themselves grow with the text only up to 130%, so the row always fits
beside the title.

### Layout

The Codex panel has two sections:

- **Left pane** — the guide list. Guides are grouped under their category heading; click any guide to read it. At the bottom is the hidden-guide toggle.
- **Right pane** — the detail view for the selected guide: title, completion badge, the pin/hide pills, the body text, and any upcoming (locked) steps. The **Upcoming Steps** section only appears when the guide actually has locked steps left; for everything else — most quests — the guide text takes that space instead.

Entries marked `category: "Crafting"` in YAML are grouped under a `CRAFTING` heading in the list. Entries without a category appear under `GENERAL`.

### The Codex window

The Codex is drawn as one of Valheim's own windows: the **player inventory** frame, with the same
carved border, the same darker interior boxes behind the guide list and the guide text, the same
buttons (including their hover and press states), and the same font the inventory letters itself
with.

None of that is shipped with the mod. It is read from the inventory window the running game already
has in memory, which means two things worth knowing:

- The Codex matches **your** install — if a UI mod restyles the inventory, the Codex follows it.
- If the art cannot be found for any reason, every part of the panel falls back to the flat colour
  fills earlier versions used. Plainer, never broken. The mod logs a `[vanilla-ui]` line at startup
  naming what it resolved.

The window takes about 80% of the screen height at any resolution and GUI scale, keeping the
inventory frame's proportions so its border is never stretched. Change your resolution or GUI scale
and the next time you open the Codex it re-fits itself.

**Since 0.13.0 the `rune` reading card and the NPC conversation panel are drawn the same way**, so
every ServerGuide surface now shares one font, one palette and one frame.

**Buttons grow to fit their text (0.13.0).** Padding inside every button is larger, and a label that
does not fit on one line now wraps instead of running out past the button's edge — the button gets
taller to hold the second line with its padding intact. On a narrow window or at a high GUI scale
the `Pin to Tracker` / `Hide from list` bar and the `Show hidden` footer may therefore be a line
taller; whatever sits below them moves down rather than being painted over.

### Scrolling the guide list

The list is one continuous column. Scroll it with the **mouse wheel** anywhere over the pane, or drag the thin scrollbar down its right edge — the scrollbar only appears when there are more guides than fit, so its presence is the cue that there is more below.

While the Codex is open the wheel belongs to the Codex: it does **not** zoom the camera or cycle your hotbar. The right pane's guide text and the "Upcoming Steps" section scroll the same way.

> **Earlier versions paged this list** with `[<] Page 2 / 4 [>]` arrows in the footer. Those are gone — a category that straddled a page break had to repeat its heading, and hiding a guide reshuffled everything onto different pages.

A long-running server accumulates guides indefinitely: every guide a player has ever triggered stays listed. If a player's list is getting unwieldy, the hide feature below is the answer.

### Hiding guides you are done with

Select a guide and click the **`[ ] Hide from list`** pill in the right pane (next to `Pin to Tracker`):

```
[ ] Hide from list        ->  [x] Hidden — unhide
```

Unlike the tracker pin, this works on **completed** guides too — usually exactly what you want out of the way.

To bring one back, click **`[ ] Show hidden (N)`** at the bottom of the left pane. Hidden guides reappear in the list dimmed and marked with `[-]`; select one and click the pill again to unhide it. Click the toggle again to return to the normal list.

**Hiding is display-only and per-character.** A hidden guide still fires, still tracks on the Progress Panel, still announces to Discord, and still pays its rewards — it simply does not occupy a row. The preference is stored as `VSG.hid` in that character's progress file on the server ([Player Progress Storage](Player-Progress-Storage)), so each of your characters keeps its own hidden list — per server, since each server keeps its own progress files.

Admins should know that `vsg_reset` clears the hidden flag — both `vsg_reset all` and `vsg_reset <id>`. A quest that was reset for retesting must not stay invisible in the list.

### Pinning quests to the Progress Panel

When you select an **in-progress, trackable** quest, a **`[ ] Pin to Tracker`** pill appears in the right pane (it reads `[x] Pinned to Tracker` once pinned):

- Click it to **pin** the quest to the [Progress Panel](#progress-panel-hud-tracker) (F10). Pinning also unhides the panel.
- Click again to **unpin** it. Unpinning an auto-pinned quest sticks — it is never re-pinned for you.
- The pill only appears for quest types that can show progress on the panel: guide chains, multi-count `kill` quests, multi-count `npc_item_submit` quests, and `item_acquired` count/goal quests — and only while they are in progress. **Finished quests and one-off tips show no pill.**

This lets each player curate their own objective list instead of seeing every active quest at once.

### Disabling the Codex

Set `CodexEnabled: false` in the BepInEx config to disable the Codex and its hotkey entirely.

| Config Key | Default | Description |
|---|---|---|
| `CodexEnabled` | `true` | Enable the Codex, its hotkey and the inventory Quests button |
| `CodexKey` | `F3` | Codex hotkey |
| `CodexFontScale` | `100` | Text size (%) for the Codex and the HUD tracker, 60–200 |
| `InventoryButtonEnabled` | `true` | Show the inventory Quests button |
| `InventoryButtonPosition` | *(empty)* | Written when the player drags the button; clear to reset |

---

### Making Entries Appear in the Codex

Any entry with a `title` appears in the Codex. Entries without a `title` are functional but invisible in the Codex browser.

```yaml
- id: forge_bronze
  title: "The Bronze Age"       # shown in Codex
  category: "Progression"       # Codex group
  steps:
    ...
```

---

### Codex Body Text — `description`, `message`, and `summary`

The body panel in the Codex right panel shows different text depending on the entry state.
Priority order (highest first):

| Chain state | What is shown |
|---|---|
| **Complete** — `summary:` is set | `summary` — a "Quest Complete" header followed by the recap text |
| **Complete** — no `summary:` | Last step's `message` (the text that fired when the final step completed) |
| **In progress** — current step | `description` (falls back to `message` if `description` is absent) |

Use `description` to tell the player **what to do** to advance the current step.
Use `message` for the text that fires **when the trigger fires** (reward, lore, follow-up tip).
Use `summary` on the **entry** (not a step) for a short recap shown after the quest is done.

```yaml
- id: ward_chain
  title: "Protective Ward"
  category: Building
  summary: >
    You placed a ward and learned about passive repair, raid blocking, and
    the Valkyrie taxi system. Your base is now protected.
  steps:
    - trigger:
        type: build
        piece: guard_stone
      display:
        mode: rune
        topic: "Protective Ward"
      description: >
        Build a Protective Ward to claim your base.
        Open your hammer's building menu, find the ward under Misc,
        and place it inside your base perimeter.
        Required: 5 Fine Wood, 5 Greydwarf Eye, 1 Surtling Core.
      message: "Your ward is active. ProtectiveWards adds passive repair, raid blocking, and rain protection inside the radius."
```

While the player is on this step the Codex body shows the `description` (build instructions).
Once the chain is complete, the Codex body shows the entry-level `summary` if one is set,
otherwise it falls back to the final step's `message`.

### Text tokens in the Codex and tracker

**Since 0.9.1**, `{playerName}` (or `{player_name}` — same thing) and `{biome}` expand in the
Codex and on the tracker: quest titles, `summary`, body text, step `message`/`description`,
the greyed-out upcoming-step labels, and the tracker's hover tooltip. Earlier versions printed
the token literally here, even though the same text rendered correctly in the popup that fired.

Tokens tied to a specific event — `{creatureName}`, `{itemName}`, `{rank}`, and friends — are
left exactly as written on these panels. The Codex is read at any time, with no triggering
event to resolve them against, and leaving the placeholder visible is better than silently
dropping the word. They still expand normally in the message shown when the entry fires, so
prefer a literal name in `description`/`summary` text meant for the Codex.
