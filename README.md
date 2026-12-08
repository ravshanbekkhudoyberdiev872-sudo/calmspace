# CalmSpace

An ambient sound mixer for studying: eight nature sounds, a focus timer, and a calm night scene that reacts to what you play.

The whole app is one file, `index.html`. There are no sound files and nothing to install.

## Features

- **8 sounds, made live in the browser** with the Web Audio API (filtered noise and oscillators): rain, thunder, wind, fireplace, ocean, birds, stream, deep noise
- **Gentle fades** when a sound turns on or off
- **A volume slider on every tile** and a **master volume**
- **4 ready-made mixes:** Rainy cabin, Night beach, Forest morning, Deep focus
- **Save my mix:** keeps your master volume and playing sounds in your browser, and brings them back with the **My mix** button
- **Focus timer** with a progress ring (15, 25, 45 or 60 minutes), start, pause and resume
- **Soft 5-second fade-out** of all sounds when a session ends
- **Daily stats** (finished sessions and minutes) and a **weekly bar chart**
- **Animated night scene:** stars and hills, rain when Rain is on, a warm glow with sparks for the Fireplace, lightning flashes with Thunder
- Works on phones, tablets and laptops, and can be used with the keyboard

## How to use

1. Open the page and click a tile to start a sound. Browsers only allow sound after a click, so nothing plays by itself.
2. Move a tile's slider to set its level, or pick a mix to set everything at once.
3. Choose a length, press **Start**, and focus. When the time is up, the sounds fade out.

## Run it on your computer

Download `index.html` and double-click it. It opens in your browser. An internet connection is only needed for the two Google Fonts (Fraunces and Inter); without it the page uses a plain fallback font.

## Publish it with GitHub Pages

1. Create a free account at github.com and click **New repository**.
2. Name it `calmspace`, choose **Public**, and click **Create repository**.
3. Click **uploading an existing file**, drag in `index.html` and `README.md`, then click **Commit changes**.
4. Open **Settings**, then **Pages**.
5. Under **Build and deployment**, set **Source** to **Deploy from a branch**. Set **Branch** to `main` and the folder to `/ (root)`, then click **Save**.
6. Wait one or two minutes and refresh. Your site is at `https://YOUR-USERNAME.github.io/calmspace/`.

To update the site later, open `index.html` in the repository, click the pencil icon, paste the new code, and commit.

## Good to know

- Your saved mix and your stats live in your own browser (`localStorage`). They are not shared between devices.
- Refreshing the page stops the sounds and resets the timer to 25:00. Stats and My mix are kept.
- If your device is set to reduce motion, the lightning flash and the star twinkle are turned off.

## Make it yours

- **Mixes:** edit the `mixes` list near the bottom of `index.html`. Each line is a name plus the sounds and levels (0 to 1).
- **Timer lengths:** edit the `[15, 25, 45, 60]` list in the timer section.
- **Colours:** the palette is at the top of the file in the `:root` block.

## Built with

Plain HTML, CSS and JavaScript. Fonts: Fraunces and Inter (Google Fonts).
