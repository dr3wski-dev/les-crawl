# LES Bar Crawl

A snowy 3D map of the Lower East Side bar crawl: bar pins, bar list, drink log, chug timer with camera, and a side quest wheel for each bar.

Everything is static. There is no build step and no server. All data (drinks, chug times, video clips, finished quests) stays on each phone in the browser's local storage.

## Files
- `index.html`: the whole app, with the 3D engine (three.js r128) built in
- `manifest.json`, `icon-180.png`, `icon-192.png`, `icon-512.png`: home screen app setup
- `sw.js`: offline support (only turns on when served from github.io)

## Deploy
GitHub Pages from the `main` branch, root folder.
