# Release notes

## [0.2.6] - 2026-12-26

### New
- **In-game overlay**: the lobby shows on top of Valorant, no Alt-Tab needed (ranks, Sightline Rating, smurfs, parties and win probability). It appears on its own when agent select and the match start, then with the F8 key. Pick the key and behaviour in Settings → In-game overlay. Valorant must be in "Windowed Fullscreen".
- **Derank shields**: the number shown is now the real one, provided by Riot, instead of an estimate.

### Improvements
- **English**: the whole app is translated, including error messages, Valorant patch notes, release notes and the tray menu.
- Lobby player data is now requested from Riot only once: faster display.

### Fixes
- **Calibration**: the sample count could drop to zero at launch while every cached match was being read again. It is now kept between launches.
- In English, ongoing passes did not show their progress.

## [0.2.5] - 2026-11-05

### Fixes
- **Memory**: on first launch, Sightline could use several gigabytes of memory and slow down the whole PC. The match cache is now read one match at a time.
- **Disk space**: the match cache is compressed (about 10 times smaller). Old matches are converted in the background on first launch.

## [0.2.4] - 2026-11-05

### New
- **Win probability**: as soon as all ten agents are known, Sightline estimates your chances of winning (SLR, ranks and smurfs of every player), then the **Live Win Probability** changes every round with the score, along with a graph of the match.
- **Act triangles** redrawn like in the game: metal frame, flat cells (division 1) or bevelled ones (thin edge in division 2, thick in division 3), ornaments based on win milestones, best rank of the act, act dates and RR recorded at the end of the act.
- **Friends ranking**: a new tab ranks your friends by Sightline Rating, from S to E.
- **Fonts**: five typefaces to choose from in Settings → Appearance.
- **English**: Sightline is available in English (Settings → Language), and follows the Windows language on first launch.

### Fixes
- The glow around rank rings (profile and history) is no longer cut off.

## [0.2.3] - 2026-10-30

### New
- **Profile card**: new vertical format with ranks, Sightline Rating, stats, role and favourite agent, and a preview before saving.
- **Rating for every match**: click a match's rating, in the history or on the scoreboard (for every player), to see why it was given, what went wrong and what to fix next time.
- **Live**: button to leave agent select without restarting the game.
- **Locker**: export your loadout as an image, with the inventory value in VP.
- **Discord status**: what you are doing (menu, queue, agent select, match with map, mode, agent, score and rank) shows on your Discord profile. Can be turned off in the settings.
- **Maps** (Info tab): recommended composition, the site where each agent does best on attack, and video lineups.
- **Skins**: full screen preview, videos included.
- **Party**: every mode currently open, and custom games.
- **Friends**: the list of friends who are no longer on your list, with a Windows notification when it happens.

### Improvements
- **Enemy parties**: players queued together on the enemy team are now detected.
- More accurate **smurf detection**: RR gained per win, recent climb, past peak and first kills.
- **Sightline Rating**: the profile rating now only counts ranked matches, whatever filter is shown. Every match keeps its own rating, whatever the mode.
- **Deathmatch** games show up in the history.
- **Performance mode**: Sightline turns its animations off during a match to weigh less on your FPS.

## [0.2.2] - 2026-10-29

### New
- **Profile**: RR ring around the current rank and derank shields in division 1 (crossed out, half or full).
- **History**: every ranked match shows the RR gained or lost and the resulting rank, with an arrow on promotion or demotion.
- **Live**: click a player's rank to see their current rank, peak and act triangles.
- **Shop**: click a skin, a bundle or a night market offer to see variants, levels and videos.
- **Loadout**: every skin in the game, with filters for owned, not owned, favourites, weapon and edition.
- **New tabs**: Bookmarks (followed profiles with a note), Names (Riot ID changes spotted) and Purchases (content added to your account).
- **Profile**: wins by agent and by map, matches played by role, and an act triangle that tells each rank's divisions apart.
- **Suggested role**: click your SLR and Sightline tells you which role best fits your playstyle, and why.
- **Themes**: Graphite, Ember, Neon, Emerald and Chroma, an animated rainbow like keyboard lighting.

### Improvements
- RR and rank refresh when you come back to the profile after a match.
- The Info tab no longer stutters when showing agents and maps.

## [0.2.1] - 2026-10-29

### New
- **Automatic updates**: Sightline checks for new versions at startup, then every 6 hours, and installs them in one click.

## [0.2.0] - 2026-10-28

### New
- **Beta access through Discord**: sign in with your Discord account, lock screen without the tester role and an **Account** tab (avatar, name, role badge).
- **Act triangle** on the profile: your ranked wins by rank for every act, with previous acts as thumbnails.
- **All-time peak** with the episode and act where it was reached, and the current episode under the current rank.
- **Share as PNG**: the profile card and the shop export as high definition images.
- **Featured bundle** as a large banner in the shop, with the price of the collection.
- **Companion skins**: a pack can offer costumes (`pikachu_detective_idle.gif`).
- **Updates**: a window offers to install the new version in one click, and this page shows the release notes.

### Fixes
- Live also refreshes while Sightline is minimised, and no longer stops on an HTTP 400 error at the end of agent select or of a match.
- Parties stay visible for the whole match, and also appear on the profile's scoreboard.

## [0.1.2] - 2026-10-28

### Fixes
- The smurf notification works whichever tab is open, even with the window minimised.

## [0.1.1] - 2026-10-27

### New
- Themes (including animated backgrounds) and a desktop companion that reacts to your SLR.
- Clickable SLR ring: rating details.
- Goal tab, game settings profiles and Valorant patch notes.
- Live score in the Live tab, lobby skins, Info tab and rating comparison.

### Fixes
- Loadout and party mode change (HTTP 404).
- Names missing from match details.

## [0.1.0] - 2026-10-26

- First version: Live, party, career, Sightline Rating, smurf detection, shop, leaderboard and friends.
