# Senior Hub
Save path: C:/MarvelApps/seniorhub/README.md

Live (once pushed): https://smarvel1963-ops.github.io/seniorhub/ - app #14 of the Marvel Corp Hub family (Scott 2026-12-15 "Big buttons",
2026-12-16 "Yes, build it"; plan and the approved pages: C:/MarvelApps/docs/new_apps/senior_hub/).

This repo is Senior Hub's OWN shell: index.html, manifest.json, icons, sw.js and privacy.html. The app itself is the shared Hub engine in the
Day Hub repo, run with window.DH_MODE = "senior" plus seniorscam.js (the list of tricks), senior.js (data, taps), seniorpages.js (every page)
and seniortiles.css (the look, loaded only here).

- Own data on the phone (seniorhub.v1, S.sn; plans are S.events); pictures in IndexedDB (seniorhub.photos), never in the backup, emptied by Erase.
- Look since 2026-12-21 "Active Life" (Scott "Yes, switch it"): blue bar with Help on top, green banner on every page, five tabs at the bottom (Today, Savings, Explore, Circle, More); the key numbers are hidden on screen but still work on a computer.
- One job per page, Back top left, Help top right, never more than two taps from Today.
- It never says someone owes money, qualifies, is sick or is safe. The scam check on the phone answers first; the AI helper can only make it more careful.
- Nothing is sent by itself: every message is the person's own text message, shown first.
- Icons: drawn in code by the script kept in C:/MarvelApps/docs/new_apps/senior_hub/make_senior_folder.py.
- Release order: push THIS repo first (and turn on GitHub Pages), then the Day Hub repo.
- Tests: the Day Hub repo (python tests/test_senior.py; plus tests/run_tests.py for the whole engine).
