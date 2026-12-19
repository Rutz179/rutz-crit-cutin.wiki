# Character voices

A short shout when a character attacks, is hurt, goes down or casts a spell. **No voice files come with the module** — you use your own. Until you pick a voice folder (or add files by hand) nothing plays.

> **Voice packs are copyrighted, so they can't be shared with the module;** the pictures below use an example pack. Find voice packs you may use online, put them in your Foundry data folder, and pick that folder.

## When they play
| Kind | Plays when |
|---|---|
| **When attacking** | an attack roll is made (a Strike, or any attack-roll check) |
| **When hurt** | the character really loses hit points — a damage card nobody applies stays silent |
| **When badly hurt** | a hit of ¼ of max HP or more; empty: a *hurt* sound plays |
| **When going down (0 HP)** | HP reaches 0; empty: a *hurt* sound plays |
| **When casting a spell** | a spell is cast. The spell's own attack roll stays quiet |

Attack and spell sounds work in PF2e, D&D 5e and Call of Cthulhu 7e. Hurt and down sounds follow the character's HP, in any system that keeps it in the usual place.

Every computer plays them for itself. A roll a player can't see plays nothing for them. To keep it from getting noisy there is a pause per character and kind, a chance, and a limit when a crowd gets hit at once (see [Settings](Settings#character-voices)). Tokens made from one sheet count as one character.

## Setting a voice
Open it from any of these:
- the character sheet's header ⋮ menu → **Character voice** (newer sheets);
- **Voice** at the bottom of the [cut-in editor](Critical-Cut-ins#the-per-character-editor);
- *Configure Settings → Character voices → Set voices* — a list of characters, each with a small button that opens **Pick a voice** directly.

In the voice window each kind has up to eight sound files; one plays at random (never the same one twice in a row). For each row you can type or pick a file, listen to it (▶) and remove it; **Add a sound** adds a row. **Pitch** changes how high the voice is — the speed moves with it, like tape. **Save** stores it on the character. Owners and the GM can edit a character's voice.

## Pick a voice

<img src="https://raw.githubusercontent.com/Rutz179/rutz-crit-cutin/main/media/EN_15.gif" alt="Pick the voice folder in the settings, pick a voice, and every kind of sound fills in" width="800">

**Pick a voice** fills all the kinds at once from a folder of voice packs, so you don't set files one by one.

1. The GM chooses the **Voice folder** in the settings (*Character voices* tab).
2. Arrange it as `folder / group / voice / files` — the group is for example *Female* or *Male*, and a file's kind comes from the start of its name: `Attack-01`, `Damage-01` (hurt), `CDamage-01` (badly hurt), `Death-01` (down), `Spell-01`. A voice with only other names is treated as lines and used for attack and spell. A *Sound Effects* group is skipped.
3. In **Pick a voice**: search by name, filter by group, press the small icons on a card to hear each kind, then **Use this voice** (or double-click a card). Opened from the voice window, it fills the rows and you press **Save**; opened from the character list, it saves right away.

The GM's reading of the folder is kept, so players can pick from it too (players can't browse files themselves). **Read the folder again** refreshes it after you add files. With no folder set the window says *Pick a voice folder in the settings first.*

<img src="https://raw.githubusercontent.com/Rutz179/rutz-crit-cutin/main/media/EN_20.png" alt="Pick a voice: cards by name with each kind's sounds, a group filter and Use this voice" width="560">

## With PF2e Creature Sounds
If that module is on, a character with voices set here uses them instead of its Creature Sounds set (saving sets its Creature Sounds to *none*; emptying the voices puts back what it had). Characters without voices here are left to Creature Sounds. Spell sounds are always this module's. *Hold PF2e Creature Sounds to this too* puts Creature Sounds' sounds through the same chance and pause.

Next: [Landing page](Landing-Page)
