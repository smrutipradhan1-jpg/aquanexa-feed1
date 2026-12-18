# aquanexa-feed1

Public data feed for the AquaNexa app's Tender finder (New Kalinga Enterprises, Dhenkanal, Odisha).

- `adb.json`: open Asian Development Bank tenders, refreshed once a day from ADB's public tenders page as a visitor sees it. The app reads it from `https://raw.githubusercontent.com/smrutipradhan1-jpg/aquanexa-feed1/main/adb.json`.
- It holds public tender notices only (title, country, sector, deadline, link to the official notice). It holds nothing about app users.
- Always read the full official notice before bidding; the notice is final.

Written by `tools/tenders/feed.js` in the AquaNexa app repository.
