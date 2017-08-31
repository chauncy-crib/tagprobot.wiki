## Install Tampermonkey

Tampermonkey is a Google Chrome extension that can be found [here](https://chrome.google.com/webstore/detail/tampermonkey/dhdgffkkebhmkfjojejmpbldmpobfkfo?utm_source=plus).

## Setup Tampermonkey to Auto-Pull from a Local File

First, you have to allow Tampermonkey to have access to local files. Go to your Google Chrome extension settings for Tampermonkey and check `Allow access to file URLs`. Now, open your Tampermonkey Dashboard, create a new user script, and paste the following code:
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
Hit save on your user script. Now every time you run the website indicated in the `@include`, Tampermonkey should read from your local specified file. **Note:** this will take ever so slightly longer than hard-coding a user script into the Tampermonkey editor, though I doubt this delay will cause any problems