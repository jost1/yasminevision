# YasmineVision (Yasmine TV)

[Watch Yasmine TV on GitHub Pages](https://jost1.github.io/yasminevision/)

A retro channel-surfing television for Yasmine Bleeth clips, built with HTML, CSS, and JavaScript. Videos play through their original YouTube embeds; no video files are hosted here.

## Run locally

No dependencies or build step are required. Serve the `dist` directory with a static web server, for example:

```sh
python3 -m http.server 8000 --directory dist
```

Open `http://localhost:8000`. Embedded playback is subject to browser autoplay settings and YouTube embedding availability.

## Development and deployment

`dist/index.html` is the complete source and deployable page. GitHub Pages serves `index.html` from the root of the `gh-pages` branch. After each update, copy `main:dist/index.html` to `gh-pages:index.html` and keep the ChatGPT Sites deployment synchronized. Changes to `main` alone do not update Pages. Hosting-specific configuration and credentials are not included in this public repository.

Channel definitions are in the `channels` array in the page script. Add or replace curated YouTube video IDs there.

Unofficial fan project; all video rights remain with their respective owners.
