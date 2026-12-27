# Dairy farm app

A phone app for a small dairy farm: milk entry, breeding dates, reports and the milkman's account.
It opens without internet and sends saved entries when the connection returns.

- `index.html` is the whole app. `sw.js` keeps it working offline.
- `config.js` holds the Firebase web address and key. These are public by design; `database-rules.json` and the PIN accounts protect the data.
- Farm data, photos and PINs live in Firebase, never in this repository.
- After changing any file other than `index.html` or `config.js`, raise the version number in `sw.js`.
