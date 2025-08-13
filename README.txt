x-heartprint (v0.2.8)

install:
1) clone the folder somewhere on your PC.
2) in chrome: open chrome://extensions
3) enable developer mode (top right)
4) click "load unpacked" and select the unzipped x-heartprint folder
5) click the toolbar icon -> toggle "enabled" to ON

behavior:
- listens for like (heart) clicks on x.com only
- 300ms after the click (post-animation), captures the visible tab as PNG
- saves to Downloads/x-heartprint/ with unique filenames
- stores {id, ts, url, filename} in chrome.storage.local
- options page lets you export likes.json and clear the db
- tweet IDs are stored also in screenshots' file names

notes:
- only captures when the x.com tab is active + window is focused (chrome limitation)
- mv3, offline only, no telemetry

file list:
- manifest.json
- background.js
- content.js
- injected.js
- popup.html, popup.js
