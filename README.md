<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.png">
    <img src="images/logo-light.png" alt="CStwools" width="482">
  </picture>
</p>

<p align="center">
  <b>Understand your CS2 matches and get better.</b><br>
  A free Windows app that analyses your demos for you.<br>
  In the same window: a soundboard, grenade lineups, your skin inventory, pro matches and RGB lighting.
</p>

<p align="center">
  <a href="https://github.com/CStwools/CStwools/releases/latest/download/CStwools.zip"><b>Download CStwools</b></a> ·
  <a href="#install">How to install</a> ·
  <a href="https://github.com/CStwools/CStwools/releases">All versions</a> ·
  <a href="https://cstwools.com">Website</a> ·
  <a href="https://discord.gg/ua7U6u9ZU4">Discord</a> ·
  <a href="https://ko-fi.com/cstwools">Ko-fi</a> ·
  <a href="README.fr.md">Français</a>
</p>

![The Stats overview: last session, rating, rank and form](images/stats-overview.webp)

## Stats: your matches, analysed for you

Connect your Steam account by scanning a QR code. CStwools pulls your match history, then downloads and analyses the demos of your matches, even with CS2 closed.

Faceit doesn't let apps download its demos: you click "Download demo" on their site, and CStwools does the rest.

### After every match

- Report on the match and on the whole session: aim, duels, trades, utility, economy
- 2D replay of every round, with the shots and the grenades, plus heatmaps
- HLTV Rating 3.0, estimated from the demo (current map pool only, Rating 2.0 on the other maps)
- Automatic clips of your best rounds, recorded with OBS

![Report of a match in Stats](images/stats-report.webp)

![2D replay of a round in Stats](images/stats-replay.webp)

### To get better

- A coach compares you to the players in your own lobbies, skill by skill and map by map
- 3 priorities to work on, each with a drill and a target in numbers
- The situations to review, opened in the replay just before they happen

![The coach in Stats: overall score, strengths and weaknesses](images/stats-coach.webp)

### Your profile

- Player card: your role on each side (entry, lurker, anchor, rotator...), your weapon and your style
- Your rank in Premier, Faceit and Competitive, your progress over time and your records
- Your heart rate on screen while you play, with a compatible Bluetooth watch or chest strap

### With your friends, and the pros

- "Who carries?": you and your friends, over the matches you played together
- Demo analyser for matches you didn't play in: drop in the demo of a pro or a friend, your own stats don't change

!["Who carries?" in Stats](images/stats-friends.webp)

## Five more tools in the same window

You turn on the ones you want and hide the rest. The app is in English and French.

![The CStwools window with its six tools](images/app.webp)

### CSBoard

- Plays your sounds into your CS2 mic
- Sound list on top of the game, usable with the numpad while you keep moving
- Hotkey, volume and categories for each sound
- Voice changer with 14 voices: radio, robot, helium, demon...

![The CSBoard sound list on top of CS2](images/csboard.webp)

### Grenades

- One key opens the lineups on top of the game
- Follows your map, your side and the grenade in your hand
- Lineups from csnades.gg, from the pro demos you drop in, and your own
- Record a lineup in game and share it with your friends
- In practice, "Put me there" moves you to the exact spot, aim included

![A smoke lineup on Mirage in Grenades](images/grenades.webp)

### Inventory

- What your inventory is worth on Steam and CSFloat, and how it changes over time
- Float, stickers, charms, Doppler phase and fade % of each skin
- Log of what comes in and what goes out
- Wishlist and price alerts

![An inventory with its Steam and CSFloat value](images/inventory.webp)

### Esport

- Live pro matches, schedule, results, tournaments and world ranking
- Notifications for your favourite teams, players and tournaments
- "Me vs the pros": your stats next to those of the pro you pick

![Me vs the pros in Esport](images/esport.webp)

### RGB (beta)

- Your lights follow the game: team, health, ammo, bomb countdown
- Effects for kills, headshots, flashes, being on fire...
- Live preview and simulator, to try it without launching CS2

Only tested with Corsair (iCUE) and OpenRGB. Other brands may not work.

![Live preview of the keyboard in RGB](images/rgb.webp)

## Install

1. Download [`CStwools.zip`](https://github.com/CStwools/CStwools/releases/latest/download/CStwools.zip) (186 MB) and unzip it wherever you like. There is no installer.
2. Run `CStwools.exe`. The first time, Windows shows "Windows protected your PC" because the app isn't signed: click **More info**, then **Run anyway**.
3. Choose your language, your tools and their features. Connecting your Steam account is optional.

When a new version is out, CStwools offers to install it.

> [!NOTE]
> The files called "Source code" on the releases page only contain this page and its pictures. GitHub adds them by itself. The app is in `CStwools.zip`.

## What you need

| | |
|---|---|
| **System** | Windows, 64-bit. No Mac or Linux version. |
| **CS2 display mode** | Fullscreen windowed, to see the sounds and lineups on top of the game. |
| **OBS and FFmpeg** | Only for the clips and lineup videos. CStwools downloads them from their official sites. |
| **VB-Cable** | Only for CSBoard. CStwools downloads it too, and Windows asks for your permission. |
| **Disk space** | About 5 GB per recorded match if you turn on the clips, 40 GB at most. |

## Without a Steam account

| Tool | What works |
|---|---|
| CSBoard, Grenades, RGB | Everything |
| Esport | Everything except "Me vs the pros" |
| Inventory | Paste the link to your Steam profile. Your inventory has to be public. |
| Stats | Only the demo analyser |

## Questions

**Can I get banned?**
CStwools doesn't read the game's memory and injects nothing into it. The state of the match comes from Game State Integration, an official Valve feature. The rest comes from your demos and your Steam history. It shows you nothing about your opponents during a match.

Faceit bans software that gives an unfair advantage, without saying whether showing lineups during a match counts. Their support couldn't tell me: it's up to you for your Faceit matches.

**Where does my data go?**
It stays in the app's `data` folder, on your PC. There is no CStwools account. Nothing is sent to its creator: no usage statistics, no ads. The app goes online to get your matches, prices, lineups and pro matches. It only posts to Discord if you set that up.

**How do I erase my data?**
For one tool: quit CStwools, then delete its folder in `data` (for example `data\stats`). For everything: disconnect your Steam account in Settings, turn off *Launch when Windows starts*, quit CStwools and delete its folder. Two small files are left to delete in CS2's `game\csgo\cfg`: `gamestate_integration_cstwools.cfg` and `cstwools_lineup.cfg`. The details are in the zip's `README.md`, under *Your data*.

**What does it keep from my Steam account?**
A sign-in token on your PC, which you can remove in Settings. You sign in by scanning a QR code with the Steam app: your password is never asked for.

**Is it allowed by Steam?**
CStwools isn't approved by Valve. Steam's rules limit automatic tools, without saying clearly whether reading your own history is one of them. CStwools does it slowly, and touches neither your trades nor your purchases. If you'd rather not, part of the app works without an account.

**Is it open source?**
No. It's free under a [non-commercial licence](LICENSE.txt). The code of the 6 tools is in the zip as plain Python and JavaScript files, in the `programs` folder, so you can read what they do.

**Is it really free?**
Yes, all of it. Donations don't unlock anything.

## Bugs, ideas and support

- Questions, bugs and ideas: [Discord](https://discord.gg/ua7U6u9ZU4)
- Donations: [Ko-fi](https://ko-fi.com/cstwools), or [skins by Steam trade](https://steamcommunity.com/tradeoffer/new/?partner=25831991&token=NAcBrmW0)

## Licence

CStwools © 2026 [Donald Trunks](https://steamcommunity.com/profiles/76561197986097719). Free to use, not to sell: see [LICENSE.txt](LICENSE.txt).

This page and [cstwools.com](https://cstwools.com) are the only official places to download CStwools. Share the link, not the files: a copy found elsewhere may have been tampered with. You can show the app in videos, streams and articles, even on a channel that earns money.

CStwools is not made or endorsed by Valve. Counter-Strike and Steam are trademarks of Valve Corporation.
