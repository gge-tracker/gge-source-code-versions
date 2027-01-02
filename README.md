# gge-source-code-versions

Every version of the public Goodgame Empire files, and what each one changed.

- `reports/<version>.md`: the changes of one version, readable here
- `reports/<version>.json` and `reports/index.json`: the same, as data. [gge-tracker.com/game-updates](https://gge-tracker.com/game-updates) shows them
- `items.json`, `languages/en.json`, `Game.js`, `ggs.dll.js`: the files themselves, formatted. The git history holds the older versions

This is an unofficial fan project, not affiliated with Goodgame Studios. Game names, texts and images belong to Goodgame Studios. No image is stored here: the reports link to the official ones.

## How a report is made

1. The live files are compared with the last known ones, every hour.
2. `items.json` is compared row by row, by id, with the version before. Each difference becomes a **fact**.
3. The [official changelog](https://communityhub.goodgamestudios.com/2026/05/18/goodgame-empire-changelog/) is read, to tell which points it covers. A report is completed when the official notes come out up to three days after the files.
4. A summary is written, by AI or by plain rules. The AI only gets the facts, and a program refuses its text when a point holds a number its facts do not, or quotes an official line that does not exist.
5. The files and the report are published in one commit, whose message is the summary.

Versions from February 2019 to April 2026, and a few later ones, were rebuilt from the old `items.json` files Goodgame Studios still serves. Their date is the upload date, or the build date when the file was uploaded again years later, and they list no new image because the old picture files are gone.

Changes made on the game servers only are not in these files, so no report can show them. Empire: Four Kingdoms publishes no such files.
