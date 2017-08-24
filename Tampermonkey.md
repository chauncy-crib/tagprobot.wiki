## Install Tampermonkey

Tampermonkey is a Google Chrome extension that can be found [here](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?utm_source=plus).

## Setup Tampermonkey to Auto-Pull from a Local File

Open your Tampermonkey Dashboard, create a new user script, and paste the following code:
```
// ==UserScript==
// @name          Chauncy-Crib TagproBot
// @description   A ball of paint AI
// @author        altodyte, billmwong, davidabrahams, shanek21
// @include       http://*.newcompte.fr:*
// @require       file:<PATH_TO_LOCAL_FILE>
// ==/UserScript==
```
For example,
```
// ==UserScript==
// @name          Chauncy-Crib TagproBot
// @description   A ball of paint AI
// @author        altodyte, billmwong, davidabrahams, shanek21
// @include       http://*.newcompte.fr:*
// @require       file:/home/skelly1/Documents/tpb/tagprobot/public/bundle.js
// ==/UserScript==
```