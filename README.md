<p align="center">
  <img src="icon.png" width="128" alt="AltoLite logo">
</p>

<h1 align="center">AltoLite</h1>

<p align="center">
  <b>Every alt at a glance, without the bloat.</b><br>
  A small, fast alt dashboard for World of Warcraft Retail.
</p>

<p align="center">
  <a href="https://www.curseforge.com/wow/addons/altolite">CurseForge</a> ·
  <a href="https://discord.gg/YxFRuEPSxZ">Discord</a> ·
  <a href="https://ko-fi.com/korivash">Ko-fi</a>
</p>

---

## What it does

AltoLite keeps a snapshot of every character on your account and shows them all in one window, on any character. Log into each character once and it is saved; from then on it updates whenever you play it.

## Features

### Overview
- Class icon, class-colored name and realm
- Level and equipped item level, colored by tier against your best character
- Gold on every character, with an account total in the header

### Mythic+
- Mythic+ score with rarity colors
- The keystone each character is holding (for example `+12 Dungeon Name`)
- Best key per dungeon this season

### Great Vault
- Raid, dungeon and world rows with progress bars for each character
- Marked as out of date after the weekly reset instead of shown as current

### Weekly
- A per-character checklist for the week: vault progress, keystone run and the weekly quests you choose to track

### Currencies
- Track any currencies you pick, one column each with its icon

### Lockouts
- Raid lockouts with boss progress; expired lockouts are hidden

### Details for every character
- Click a character to expand: item level per gear slot with the lowest slots highlighted, professions, renown, played time, rested XP and when you last played them
- Hover any character for a full tooltip

### Built for daily use
- Header bar with total gold, character count, best item level, best Mythic+ score and a live weekly reset countdown
- Your current character is pinned to the top
- Search box, realm filter and sortable columns
- Minimap button and Addon Compartment entry
- Window scale, size and position are remembered; ESC closes it

## Make it yours

Open `/alto options` and go to **Appearance**:
- Color wheel for the accent, window background, header, row stripes, row hover, text and border
- Background opacity from solid down to fully transparent
- Border style, font size, row height and window scale
- Class-colored names, compact mode, show or hide the header summary
- Presets: Default Dark, Transparent, Midnight Purple, Light and Class Color, plus a reset button

Every change applies instantly, no reload needed.

## Performance

AltoLite is designed to stay out of the way:
- Nothing runs while the window is closed except event handlers
- No work at login beyond saving your current character
- The window and settings are only built the first time you open them
- Rows are reused instead of recreated, so long alt lists stay smooth
- Saved data is versioned and migrated automatically between releases

## Commands

| Command | Action |
| --- | --- |
| `/alto` | Open or close the window |
| `/alto options` | Open the settings (currencies, columns, minimap button, scale) |

You can also left-click the minimap button to toggle the window, or right-click it for settings.

## Installation

**CurseForge app (recommended):** search for AltoLite and click Install.

**Manual:** download the latest file from [CurseForge](https://www.curseforge.com/wow/addons/altolite), then extract the `AltoLite` folder into:

```
World of Warcraft\_retail_\Interface\AddOns\
```

Then restart the game or type `/reload`.

## FAQ

**Why do I only see one character?**
WoW only lets an addon read the character you are logged into. Log into each alt once and it will appear on every character.

**Is my data shared anywhere?**
No. Everything is stored locally in your WoW saved variables.

**I have an idea.**
Join the [Discord](https://discord.gg/YxFRuEPSxZ) and let us know.

## Found a bug?

Thanks for helping make AltoLite better! First install [BugGrabber](https://www.curseforge.com/wow/addons/bug-grabber) and [BugSack](https://www.curseforge.com/wow/addons/bugsack) from CurseForge (BugGrabber catches the error, BugSack lets you see and send it), then play until the bug happens again.

1. **Send it in game (best):** open BugSack (click its minimap icon or type `/bugsack`), go to the session with the AltoLite error, click **Send bugs**, type `Korivash-Area52` (Korivash on the realm Area 52) and click **Send**. This works while Korivash is online and his character can be reached from your realm.
2. **Or send it on Discord or GitHub:** in BugSack, click into the error and copy it with Ctrl+A, then Ctrl+C. Post it to Korivash on Discord in [Korivash HQ](https://discord.gg/YxFRuEPSxZ), or open an [issue on GitHub](https://github.com/Korivash/Altolite/issues).

A quick note about what you were doing when it happened helps a lot.

## Support

If you enjoy AltoLite, you can support development on [Ko-fi](https://ko-fi.com/korivash).

## License

MIT License. See [LICENSE.txt](LICENSE.txt).
