# Hexspire

A 3D medieval mountain-climbing board game for 2–6 players, played around a virtual table in your browser.

## Play
Open `index.html` in a modern browser (Chrome, Edge, Firefox or Safari). No install or build step.

- **On one device:** choose how many people share the screen and how many bots, then start. A curtain hides each player's cards between turns.
- **Online with friends:** one person clicks **Create a table** and shares the 5-letter code. Friends open the same web page, type the code and click **Join table**. The host adds bots if wanted and deals in.

Online play is peer to peer (WebRTC through the free PeerJS service). The host's browser runs the game, so the host should keep their tab open. Players on very strict networks (some offices and schools) may not be able to connect.

## Put it on GitHub Pages
1. Create a new public repository on GitHub (for example `hexspire`).
2. Upload `index.html`, `README.md` and `.nojekyll` from this folder to the root of the repository (Add file → Upload files → Commit).
3. Go to **Settings → Pages**, set **Source** to *Deploy from a branch*, pick the `main` branch and the `/ (root)` folder, and save.
4. After a minute your game is live at `https://<your-username>.github.io/hexspire/`. Send that link to your friends.

## Controls
- Drag to orbit, scroll to zoom, **W A S D** to pan, **Q / E** to rotate, **F** for fullscreen.
- Click one of your groups, pick units in the bottom dock, press **March**, then click a gold ring.

The game loads three.js, its OrbitControls and PeerJS from public CDNs, so it needs an internet connection.
