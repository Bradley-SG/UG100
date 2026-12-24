# Unblocked Games 100: game files

Every game on https://sites.google.com/view/unblocked-games100/ that needs files, one folder per game.
Each folder name matches the game's page address on the site (e.g. `slope/` is `/slope`, `basketball-random/` is `/Basketball-Random`).

Collected 24 Dec 2026 from the exact versions the site's embeds were tested with.

| Folder | Game | Type | File the embed loads | Copied from (repo @ commit, path) |
|---|---|---|---|---|
| `worlds-hardest-game/` | World's Hardest Game | Flash | `worlds-hardest-game.swf` | CTBT1/BOFA-Time @ `a5bce37` `files/world_hardest_game_1.swf` |
| `learn-to-fly/` | Learn to Fly | Flash | `learn-to-fly.swf` | CTBT1/BOFA-Time @ `a5bce37` `files/learn-to-fly.swf` |
| `learn-to-fly-2/` | Learn to Fly 2 | Flash | `learn-to-fly-2.swf` | CTBT1/BOFA-Time @ `a5bce37` `files/learntofly2.swf` |
| `learn-to-fly-3/` | Learn to Fly 3 | Flash | `learn-to-fly-3.swf` | CTBT1/BOFA-Time @ `a5bce37` `files/learntofly3.swf` |
| `bloons-td-4/` | Bloons TD 4 | Flash | `bloons-td-4.swf` | CTBT1/BOFA-Time @ `a5bce37` `files/bloonstd4.swf` |
| `bloons-td-5/` | Bloons TD 5 | Flash | `bloons-td-5.swf` | CTBT1/BOFA-Time @ `a5bce37` `files/btd5-dat.swf` |
| `age-of-war/` | Age of War | Flash | `age-of-war.swf` | Radon-Games/Radon-Games-Assets @ `b465574` `flash/Age-of-War.swf` |
| `age-of-war-2/` | Age of War 2 | Flash | `age-of-war-2.swf` | CTBT1/BOFA-Time @ `a5bce37` `files/age_of_war_2.swf` |
| `moto-x3m/` | Moto X3M | HTML5 | `index.html` | CTBT1/BOFA-Time @ `a5bce37` `motox3m/` |
| `volley-random/` | Volley Random | HTML5 | `index.html` | Radon-Games/Radon-Games-Assets @ `b465574` `html/volley-random/` |
| `basketball-random/` | Basketball Random | HTML5 | `index.html` | selenite-cc/selenite-old @ `9c74318` `basketrandom/` |
| `boxing-random/` | Boxing Random | HTML5 | `index.html` | selenite-cc/selenite-old @ `9c74318` `boxingrandom/` |
| `soccer-random/` | Soccer Random | HTML5 | `index.html` | selenite-cc/selenite-old @ `9c74318` `soccerrandom/` |
| `tunnel-rush/` | Tunnel Rush | HTML5 (Unity) | `index.html` | selenite-cc/selenite-old @ `9c74318` `tunnelrush/` |
| `retro-bowl/` | Retro Bowl | HTML5 | `index.html` | selenite-cc/selenite-old @ `9c74318` `retrobowl/` |
| `drive-mad/` | Drive Mad | HTML5 | `index.html` | selenite-cc/selenite-old @ `9c74318` `drivemad/` |
| `60s-burger-run/` | 60s Burger Run | HTML5 | `index.html` | selenite-cc/selenite-old @ `9c74318` `60sburgerrun/` |
| `run-3/` | Run 3 | HTML5 | `index.html` | BinBashBanana/gfiles @ `60ade17` `gfiles/html5/run3/` |
| `slope/` | Slope | HTML5 (Unity) | `index.html` | cookieclickerunblocked/slp @ `ddcf1d4` `(whole repo)` |
| `tunnel-rush-2/` | Tunnel Rush 2 | HTML5 | `index.html` | tunnelrush2/tunnelrush2.github.io @ `8b97478` `(whole repo)` |

Not in this repo:
- **Chess** and **2048**: original builds, the whole game is inside their embed code. No files needed.
- **Neon Blaster**: no copy of its files exists in any public library; it only runs from a third-party Google Apps Script.

## Changes made to the copies
- **Moto X3M**: removed the uploader's `ubg235` and analytics scripts, their `ubg235.html`, `404.html` and an SEO verification file, and the four sequels that were bundled in the folder (Moto X3M 2, Winter, Pool Party, Spooky Land; not on the site yet).
- **Slope**: removed the `lablockedgames.com` pre-roll ad loader.
- **Run 3**: restored Windows (CRLF) line endings in its `.txt` level files. They had been lost in every public copy; the game needs them.
- **Slope, Boxing Random**: removed their `.gitattributes` (it told Git to rewrite line endings).
- **Tunnel Rush 2**: removed the source repo's `README.md`.
- Everything else is byte-for-byte the original.

## Important: keep `.gitattributes`
The `.gitattributes` file at the top (`* -text`) stops Git from changing line endings. Without it, Run 3's levels can break again.

## Using these files on the site
The site's standard embed loads games through jsDelivr. After uploading, each game's `GAME_URL` becomes:

```
https://cdn.jsdelivr.net/gh/YOUR-NAME/YOUR-REPO@COMMIT/FOLDER/FILE
```

- `COMMIT` is the full 40-character commit ID (pin it, so a later change can't break a live game).
- `FILE` is `index.html` for HTML5 games, or `FOLDER.swf` for Flash games (see the table).
- The repository must be **public** for jsDelivr to serve it.
