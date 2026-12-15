# White Trash (test version)

A free satire game by FunnyDayz for Kalibre's album. This page is a **test build**: play it in the browser at
https://funnydayz.github.io/white-trash-play/ or download the Mac / Windows version from the Releases.

All characters and events are fictional. Game money only.

## Sharing the game (27 Nov 2026)

Share **one link**: https://funnydayz.github.io/white-trash-play/get/ (the short link points there). It puts the right
button first for the device: play in the browser, or download for Mac / Windows. Phones only see the browser button.

The Mac / Windows buttons point at the assets of the `test-2026-11-19` release (`White.Trash.-.Mac.zip`,
`White.Trash.-.Windows.zip`). **Keep those two names on that release** and replace them with `gh release upload
test-2026-11-19 ... --clobber` when a new full build is made, so the link never breaks. Updates for the games already
installed go out as `v<version>` releases (version.json + .pck, `tools/release.sh` in white-trash-game): the games
read `releases/latest/download/version.json`.

## The browser version is in pieces (14 Dec 2026)

Since 0.4 the game's pack is about 196 MB, and GitHub refuses files over 100 MB. So the export's `index.pck` is cut into
`index.pck.0`, `.1`, `.2` (`split -b 90000000 -a 1 -d index.pck index.pck.`) and `index.html` joins them before the game
starts (search for PACK_PARTS; the service worker caches the pieces). To update: export Web, cut the pack, and redo those
two small edits in `index.html` and `index.service.worker.js` (PACK_SIZE is the pack's size in bytes).
