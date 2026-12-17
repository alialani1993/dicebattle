# Roll Battles: Escape from Hell

A dark-fantasy bone-casting prototype. You are trapped in Hell and climb out up a spiral tower of seven floors, one for each deadly sin: cast bones for souls, build your bones from the faces you collect, beat each floor's three foes, then the sin itself. Lose once and the climb starts over on Floor I, but you keep souls and ash for how far you got. In battles, both sides cast in public, take turns placing bones into a five-slot lane, and resolve the lanes slot by slot. Play against the CPU or a friend online.

The game is laid out like a phone app, with five tabs:

- **Roll:** shows which floor of the tower you're on and the next foe in your way. Tap **Cast the bones** to cast five bones for souls. Numbers, ×2 Next and ×2 Total score; the game arranges the best order. **Cast ×10** and **Cast ×100** skip the show for ash: each instant cast costs 1 ash per 5 souls your casting bones average, and instant casts don't use the daily tithe.
- **Loadout:** keep as many bones as you like in one grid. Tap a bone to pick or drop it for the current preset; hold a bone (or right-click it, or press E) to edit its name, faces and skin.
- **Shop:** buy face packs and bone skins with souls. Skins come in sets (Starter, Classes, Gemstones, Cosmos); tap one to turn it in 3D and pick its color.
- **Craft:** burn spare faces to ash, and spend ash to craft the faces you want.
- **Battle:** climb the tower's seven floors (Sloth, Gluttony, Greed, Lust, Envy, Wrath, Pride); the five bones you start a climb with stay locked in until it ends, solve challenge puzzles, or play PvP against the CPU or a friend online. Each sin has its own twist, and beating it unlocks its face in packs and crafting. Every fight ends on a card showing the tower, where you are on it, and your highest climb.

Progress is saved in your browser.

## Deploy to GitHub Pages

1. Create a new repository (for example `roll-battles`) and upload these files to the root of the `main` branch:
   - `index.html`
   - `README.md`
   - `.nojekyll`
2. In the repository, open **Settings → Pages**.
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**, pick **main** and **/ (root)**, then **Save**.
4. After a minute or two the game is live at `https://<your-username>.github.io/<repo-name>/`.

There is no build step. Everything is in `index.html`.

## Playing online

1. Both players open the game's GitHub Pages link.
2. One player clicks **Play online → Host a match** and shares the 5-letter code or the copied link.
3. The other player opens the link (or clicks **Play online**, enters the code and clicks **Join with code**).

The host's rules settings are used for the match. Each player brings their own loadout from the **Loadout** screen.

How it works: the host's browser runs the match and sends the game state to the guest; the guest sends their moves back. The two browsers connect directly with [PeerJS](https://peerjs.com/) (version 1.5.4, loaded from unpkg). PeerJS's free public server is only used to introduce the two browsers.

Known limits:
- Some strict networks (certain office, school or mobile carrier networks) block direct browser-to-browser connections. If joining hangs on "Connecting…", try a different network. Fixing this for everyone needs a TURN relay server, which this prototype does not include.
- If either player closes the tab or loses connection, the other player is told within about 15 seconds and returns to CPU play.
- The free PeerJS server has no uptime guarantee.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | The whole game: rules engine, CPU opponent, bone skins (WebGL), loadout editor and online play |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |
| `README.md` | This file |

## Brand

The key symbol is the **Obsidian five**: a black die edged in gold under a gold horned crown, showing a five whose centre pip is a burning slit eye. Master files are in `brand/`: `mark.svg` (transparent), `icon.svg` (rounded tile), `icon-square.svg` (full bleed, for app stores) and PNG exports (`icon-512`, `icon-192`, `apple-touch-icon`, `favicon-32`, `mark-1024`).
