# Memory Card Game

A web app made with Navon.

## Files

| File | What it is |
|---|---|
| index.html | the app (one file: its design and code inside) |
| privacy.html | its privacy policy (a template, not legal advice) |
| manifest.json | the app's name, colors and icons for installing |
| sw.js | the offline file: the app opens without internet after the first visit |
| icon-192.png, icon-512.png, icon-maskable-512.png | the icons |
| HOW_TO_PUBLISH.txt | the steps for GitHub Pages and Google Play |

## Run it on your computer

- Quick look: double-click index.html (the offline file and installing need a web address).
- As a real app: in this folder run `python -m http.server 8000`, then open http://localhost:8000

## Publish it

1. Upload all files to a GitHub repository (for example `memory-card-game`) and turn on GitHub Pages.
2. Your app: https://<your-user-name>.github.io/memory-card-game/
3. Privacy policy (stores ask for it): https://<your-user-name>.github.io/memory-card-game/privacy.html
4. For Google Play: pwabuilder.com -> paste the address -> Package for stores -> Android.

## What it uses

- saves its data on the device (browser storage); nothing is sent to a server
- free libraries inside the page (their licence lines are in the code)

## Check by hand before publishing

| Test | What to do | What you should see |
|---|---|---|
| Test 1 | Install it on your phone from its web address (Chrome menu: Install app) | it installs as an app with your icon, not as a shortcut |
| Test 2 | Open the installed app, then turn on airplane mode and open it again | it still opens and works offline |
| Test 3 | Add or change something, close the app completely and open it again | what you added is still there |
| Test 4 | Switch the phone to dark mode | all text can be read |
| Test 5 | Open it on a small phone and on a computer | nothing sticks out, every button can be tapped |

Navon added the app files to a page that was not made as an app: check it on the phone first.
