# GameFinder

Play a short, verified demo in your browser, then jump to the App Store, Google Play or Steam to get the full game.

**Live site:** https://srpowerboy.github.io/GameFinder/

This is a static site (no server), hosted with GitHub Pages.

- `index.html`: the whole site (HTML, CSS and JavaScript in one file)
- `games.json`: the list of games (this is where you add, edit and remove games)
- `demos/`: one self-contained HTML demo per game
- `covers/`: cover art that lives in this repo (a game can also link an `https://` image instead)

## Adding a game

1. Open **Add your game** on the site, fill it in, and press **Create my submission**. It opens a prefilled GitHub issue with the game's entry.
2. Attach the demo (a single self-contained HTML file, **1 MB max**, zipped) and the cover image if you did not link one.
3. After reviewing the demo, the owner:
   - saves the demo as `demos/<id>.html` and the cover as `covers/<id>.<ext>`,
   - pastes the entry from the issue into the `"games"` list in `games.json`,
   - sets `"verified": true` once the demo has been checked, and commits.

Every game needs cover art, a `color` (background behind the cover), a playable demo, 1-3 genres, and at least one link (App Store, Google Play, Steam or a website).

## Sponsored games

Set `"sponsored": true` on a game in `games.json`. Sponsored games appear in their own labeled section at the very top of the site and never change the "Picked for you" rankings.

## Optional AI search

If `games.json` has `"aiSearchUrl": "https://your-server/api/ai-search"` (a running copy of the TryFirst backend with an API key), an "Ask AI" box appears on the home page. Leave it out and the box is hidden. The key lives only on that server, never in this site.

## How demos are kept safe

Demos are loaded as text and shown in an iframe with `sandbox="allow-scripts"` (no access to this site, cookies or storage) and a Content-Security-Policy that blocks every network request. Still, **read a demo before publishing it.**

## Sample games

The games marked "Sample game" are placeholders so the site is not empty. Delete them from `games.json` (and their files in `demos/` and `covers/`) when you add real ones.

## Notes

- Opening `index.html` straight from your computer will not work (the browser blocks loading `games.json`). Use GitHub Pages or any local web server.
- App Store, Google Play and Steam are trademarks of their owners and are used only to point to their stores.
