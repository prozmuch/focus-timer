# Focus Timer

A minimal, elegant Pomodoro-style focus timer that lives entirely in a single HTML file. No dependencies, no build step, no server required — just open it in your browser.

![Focus Timer](https://img.shields.io/badge/built%20with-HTML%20%2F%20CSS%20%2F%20JS-C45C26?style=flat-square)
![No dependencies](https://img.shields.io/badge/dependencies-none-3D7A6A?style=flat-square)

## Features

- **Four timer presets** — 25 min work, 50 min deep work, 5 min short break, 15 min long break
- **Session tracking** — counts completed sessions and persists across page reloads via `localStorage`
- **Desktop notifications** — notifies you when a session ends (browser permission required)
- **Break mode** — color scheme shifts to green when a break timer is active
- **Zero setup** — one file, works offline

## Usage

Just open `index.html` in any modern browser. No installation needed.

```bash
git clone https://github.com/YOUR_USERNAME/focus-timer.git
cd focus-timer
open index.html   # macOS
# or just double-click index.html in your file explorer
```

## How it works

Click **Start** (or tap the ring) to begin a session. The circular progress ring counts down visually. When the timer ends, you'll get a browser notification if you've granted permission.

Sessions are tracked with four dots — every four completed work sessions is one full cycle.

## Customization

All timer logic is in a single `<script>` block in `index.html`. To add your own preset, copy any `.preset` button in the HTML and adjust the `data-minutes` and `data-label` attributes.

## License

MIT
