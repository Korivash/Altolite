## 0.5.18 - 2026-12-27

### Fixed
- AltoLite loads again. Since 0.5.14 it could stop with an error at login.
- The minimap and keybind toggle for other addons works.

## 0.5.17 - 2026-12-18

### Changed
- Updated for patch 12.1.7.

## 0.5.16 - 2026-12-17

### Changed
- Updated for patch 12.1.7.

## 0.5.15 - 2026-12-11

### Changed
- Updated for patch 12.1.7.

## 0.5.14 - 2026-12-09

### Changed
- Updated for patch 12.1.7.

## 0.5.13 - 2026-12-09

### Changed
- Updated for patch 12.1.7.

## 0.5.12 - 2026-12-09
### Changed
- Updated for patch 12.1.7.
## 0.5.11 - 2026-12-04
### Changed
- Updated for patch 12.1.7.
## 0.5.10 - 2026-12-02
### Changed
- Updated for patch 12.1.7.
## 0.5.9 - 2026-12-01
### Changed
- Updated for patch 12.1.7.
# AltoLite Changelog
Release notes are also posted in #altolite-updates on Korivash HQ: https://discord.gg/YxFRuEPSxZ
This is the Retail version history. The other flavor has its own notes on the CurseForge page.
## 0.5.8 - 2026-11-09
### New
- New **More from Korivash** page in settings lists our other retail addons. Addons you already have get an Open button; for the rest you get a CurseForge link you can copy.
- Right-clicking the minimap button now opens a small menu with Settings and More from Korivash.
- The download now includes a license file: free to use, all other rights reserved.
### Fixed
- The More from Korivash page no longer causes a Lua error when another addon in the list has no window to open.
## 0.5.7 - 2026-11-08
### Changed
- The Currencies tab now shows every character's gold.
- With nothing ticked under Tracked currencies, the currencies you show on your backpack are tracked automatically.
### Fixed
- Switching characters no longer wipes an alt's data. Logging out only updates the last seen time; gold, currencies and lockouts are read while you play. Log in on each alt once to record its currencies again.
- Fixed a rare error while reading the currency list.
## 0.5.6 - 2026-11-08
### Fixed
- Setup guide: Escape closes only the guide and leaves the dashboard as it was.
- Opening the guide while it is already open just brings it to the front.
- If a fresh install logs out or reloads before finishing the guide, it is offered again on the next login (up to three logins).
## 0.5.5 - 2026-11-08
### New
- New setup guide: five short pages on what the dashboard shows, moving and resizing the window and the minimap button, the six tabs (click one to switch the live dashboard), logging in once on each alt, and ticking currencies. It opens once after a fresh install. Type `/alto setup` or use the Setup guide button in settings to see it again. Existing installs get one chat line about it.
### Fixed
- The minimap button is back. It had not been created at login since 0.3.0, so Hide minimap button and dragging the minimap button did nothing.
- The AltoLite entry in the game's Settings menu now exists right after login instead of only after the first `/alto options`.
## 0.5.4 - 2026-11-07
### Fixed
- Fixed the "AltoLite has been blocked from an action only available to the Blizzard UI" popup when pressing Escape.
## 0.5.3 - 2026-11-07
### Fixed
- Mythic+ tab: the weekly best per dungeon showed the run length in seconds instead of the key level.
- Mythic+ tab: "Best run this week" now only uses this week's runs and shows the dungeon name instead of "Dungeon". The season best falls back to an over-time run when there is no timed one.
- Great Vault tab: slot counts now count unlocked rewards (for example 4 dungeons = 2/3).
- Lockouts: boss progress could show text like "8/Heroic". It now shows the real progress and the difficulty name instead of a fixed "H".
- Alts flagged "Reset since last login" stayed flagged after you logged into them; the flag now clears once fresh data is read.
- Opening the dashboard no longer hides your own `/played` output for the rest of the session.
### Changed
- The minimap button follows the cursor while you drag it.
- Picking up gold only refreshes the quick character info, not lockouts, currencies and gear.
## 0.5.2 - 2026-11-03
### Changed
- Updated for patch 12.1.5.
- Gold amounts use the game's current coin display.
## 0.5.1 - 2026-10-30
### Changed
- The minimap button tooltip now explains how to report a bug with BugGrabber and BugSack.
- New "Found a bug?" instructions on the project page.
## 0.5.0 - 2026-10-16
### Changed
- Redesigned dashboard: an accent-bordered dark panel, an icon header, account summary tiles (gold, characters, best item level, best M+ score) and a restyled reset countdown and search box.
- Tabs are now a segmented bar with hover and active states, and the content fades in briefly when you switch tabs.
- Columns keep a fixed width and cut long text to one line (hover to read it all), header arrows show the sort direction, your current character gets a check mark, and empty tabs explain why they are empty.
- The last tab you used is remembered, along with the window position and size.
## 0.4.1 - 2026-10-16
### Fixed
- Switching tabs no longer leaves old Overview values behind in the table, and the layout refreshes after resizing or reopening the window.
- Table text stays on one line in fixed-width columns so values no longer overlap.
- The sort and current-character markers now use symbols the game font can show.
## 0.4.0 - 2026-10-16
### New
- Appearance options: live color controls, transparency, presets, border styles, text size, row height and display toggles.
### Fixed
- Duplicate characters: characters are now matched by exact name and realm, and older duplicate entries are merged into one.
## 0.3.0 - 2026-10-16
### New
- Per-character dungeon bests, equipped item levels per slot, professions, renown, played time, rested XP and a Weekly tab.
### Changed
- Updated for Retail 12.1.5.
- The window is only built when you first open it, and updates are bundled together so it stays light.
### Fixed
- Characters are saved after entering the world, so "Unknown" and duplicate entries no longer appear; existing ones are cleaned up.
## 0.2.0 - 2026-10-16
### New
- Overview, Mythic+, Great Vault, Currencies and Lockouts tabs.
- Class icons, a weekly reset countdown, vault progress, active raid lockouts and Mythic+ scores in the game's score colors.
- The window can be moved and resized, remembers its size, position and scale, and closes with Escape.
- Draggable minimap button with an option to hide it, and a bigger settings panel.
- Your current character is pinned to the top, "last seen" shows as "2 days ago", and the header shows account-wide totals.
### Changed
- Complete visual redesign with a dark dashboard, search, sorting and detailed tooltips.
## 0.1.1 - 2026-10-16
### Fixed
- The window resize grip shows its icon, and the settings checkboxes use the current game style.
## 0.1.0 - 2026-10-16
### New
- First release: an account-wide character dashboard with `/alto` and a settings panel.
