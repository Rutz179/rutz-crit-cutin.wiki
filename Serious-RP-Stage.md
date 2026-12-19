# Serious-RP stage

> **Full edition only** — the Trial has no RP stage. See [Trial and Full](Getting-Started#trial-and-full).

A visual-novel mode for talking scenes. The GM switches it on; whoever types in chat walks on stage, the one talking stands in front, and characters who go quiet step back and leave.

<img src="https://raw.githubusercontent.com/Rutz179/rutz-crit-cutin/main/media/EN_09.png" alt="Three characters on stage and the speaker's line in the dialogue box" width="900">

## Turning it on
The GM uses any of:
- the stage menu (the 🎭 button in the **Rutz toolkit** group of the left toolbar) → **Turn on serious RP mode**;
- the 🎭 button on the [speaker bar](#the-speaker-bar);
- a hotkey (*Configure Controls → Toggle serious RP mode (GM)*, unbound by default);
- a landing page button.

By default turning it on also pauses the game (and hides the pause banner), and opens the **backdrop** picker. Players' stage opens once you click something in the picker (*No backdrop* counts), so they never see last time's backdrop first; closing the picker without a pick keeps them waiting — pick again with the backdrop button on the speaker bar or the stage menu's **Choose RP backdrop**. Turning it off unpauses if the stage paused it.

**Step away:** the GM can hide the stage on their own screen only (the *Step away* button in the corner, the stage menu's *Hide on my screen for now*, or the hotkey *Hide/return to the RP stage*). Players carry on; a small sign on your screen brings it back.

## Backdrops
<img src="https://raw.githubusercontent.com/Rutz179/rutz-crit-cutin/main/media/EN_08.png" alt="The backdrop picker that opens when RP mode turns on" width="760">

- **Add picture** or **Import folder** to collect backdrops; sort them into folders (drag pictures onto a folder tab).
- Click one and it's on everyone's stage at once. **No backdrop** shows the battle map blurred.
- **Darken** dims the backdrop behind the characters.
- While a backdrop covers the map, players' view is locked (setting).

## Who stands on stage
- **Typing** in chat brings your character on (others see *"… typing…"* in the box). A line you send stays in the dialogue box.
- **Speaking** (typing, or spoke in the last few seconds): bright and in front. **Quiet** for a while: dimmed, then grey and set back. Quiet for two minutes: steps off by itself.
- 3 spots by default (4 or 5 on wide screens, setting *Characters on stage at once*). When the stage is full and someone new speaks, whoever has said least lately gives up their spot. The one talking is always drawn in front, so a winged dragon never covers them.
- Rolls, whispers and chat cards don't bring anyone on stage.
- **Voice** — with Foundry's audio/video chat (or Discord through Rutz's PF2e HUD), whoever talks can step on stage too. The 🎙 button on the speaker bar turns it on.

All the timings are in [Settings](Settings).

## The speaker bar
A row of faces above the chat box: who you can speak as.

<img src="https://raw.githubusercontent.com/Rutz179/rutz-crit-cutin/main/media/EN_07.png" alt="The speaker bar above the chat input" width="300">

- It shows your character, characters the GM gave you, and your tokens on the scene. **+** adds the selected tokens; **Alt+click** a token on the map, the speech button in the token HUD (right-click a token), or dropping an actor from the sidebar works too.
- **Click** a face to keep speaking as that character, even while you select other tokens. Click again to go back to Foundry's usual rule (the selected token, else your character).
- **Right-click** removes one you added; **Alt+right-click** opens its [stage picture & expressions](#stage-pictures--expressions).
- The GM's bar also has 🪶 **Narration** (lines without a name plate), 🎭 RP mode, the backdrop button and 🎙 voice.
- *Speaker bar* (client setting): *Auto* — always shown to the GM, and to players who have someone to speak as; *Always*; *Off*.

## Speaking rights
**Speaking rights** (stage menu, GM) hands NPCs or any other actor to a player for the stage, without changing ownership — up to 6 characters per player. Players can always speak as characters they own (setting).

## Stage pictures & expressions
Open **Stage picture & expressions** from the stage menu (current speaker) or Alt+right-click on the bar.
- **Stage picture** — the portrait by default, or a full-body picture; **flip**, **size** (automatic from the creature's size), **scale** and **height**. **Framing**: full body (feet just behind the dialogue box) or upper body (the bottom hides behind it) — detected automatically.
- **Expressions** — a keyword and a picture for each. In chat:
  - `@smile` in a line → that face for a few seconds (longer for long lines), then back;
  - `@@smile` → kept until changed;
  - `@default` → the normal picture.
  - A keyword sent on its own only changes the face; nothing is posted.
- **Speaker square picture** — how the character's face is framed in the small square on the speaker bar: the GM's setting for everyone, or **Frame this character on its own** (picture, zoom, position).

## In the dialogue box
- The speaker's name plate and line. **Typewriter effect** (setting) types it out.
- With **Polyglot**, a line in another language shows in that language's script to those who can't read it; the setting *Polyglot languages* picks *As in chat* (script, meaning and language name) or *Meaning only*.
- `@UUID[...]` links in a line can be clicked to open that item, journal or actor (if you may see it).
- Each player can hide the stage on their own screen (*Show the RP stage on my screen*).

Next: [Landing page](Landing-Page)
