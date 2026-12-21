# 🌆 Neon Lane

A synthwave arcade runner that runs in your browser. Ride the neon grid, dodge barriers, grab shards and chase the high score.

🎮 **Play it:** https://koustavbora-dev.github.io/neon-lane/

![Neon Lane](preview.svg)

## How to play

| Control | Action |
|---|---|
| `←` `→` or `A` `D` | Switch lane |
| Tap left/right side or swipe | Switch lane (phone) |
| `P` / `Esc` | Pause |
| `M` | Mute |

- 💎 **Shards** give +25 points and build a combo, up to x5
- 🟥 **Barriers** cost a life and reset your combo
- 💗 **Hearts** give a life back
- The road keeps getting faster. Your best score is saved in the browser.

## How it's built

- **One file, no libraries:** plain HTML, CSS and JavaScript with the Canvas 2D API
- **Fake 3D:** a perspective projection turns road positions into screen positions, so objects grow as they come closer
- **Neon glow:** a pre-drawn glow texture is tinted per color and blended additively, which stays fast on phones
- **Static sky:** stars, sun and mountains are drawn once to an off-screen canvas, not every frame
- **Sound:** tiny synth effects made with the Web Audio API, no audio files
- **Works on desktop and mobile:** keyboard, tap and swipe controls, sharp on high-resolution screens

## Run it locally

Download `index.html` and open it in any modern browser. That's it.

## License

MIT — see [LICENSE](LICENSE).
