# Twitch Emote & Subscriber Badge Size Test Kit (112/56/28px & 72/36/18px)

Public-domain transparent PNG test assets and a live dark/light chat background preview sheet for checking Twitch emote clarity, `28×28` / `18×18` silhouette legibility, and semi-transparent alpha-fringe ("white halo") artifacts before uploading to Creator Dashboard.

- **Live Dark/Light Chat Preview & 2026 Size Cheat Sheet**: [https://emotedock.github.io/twitch-emote-size-test-kit/](https://emotedock.github.io/twitch-emote-size-test-kit/)
- **Free Browser Twitch Emote Resizer (112/56/28px ZIP)**: [https://emotedock.com/twitch-emote-resizer](https://emotedock.com/twitch-emote-resizer)
- **Free Twitch Subscriber Badge Resizer (72/36/18px <=25KB)**: [https://emotedock.com/twitch-badge-resizer](https://emotedock.com/twitch-badge-resizer)
- **Full Twitch Emote Size & Animated GIF Limits Guide**: [https://emotedock.com/twitch-emote-size](https://emotedock.com/twitch-emote-size)
- **AI Streamer Emote & 6-Tier Badge Pack Maker**: [https://emotedock.com/](https://emotedock.com/)

## Included Transparent Test PNGs (`samples/`)

| File | Pixel Dimensions | Actual Size | Upload Limit | Target Slot |
| :--- | :--- | :--- | :--- | :--- |
| `samples/emote-112x112.png` | `112x112` | 20.4 KB | 1 MB | Twitch Custom Emote |
| `samples/emote-56x56.png` | `56x56` | 6.1 KB | 1 MB | Twitch Custom Emote |
| `samples/emote-28x28.png` | `28x28` | 2.0 KB | 1 MB | Twitch Custom Emote |
| `samples/badge-72x72.png` | `72x72` | 11.4 KB | 25 KB | Twitch Subscriber Badge |
| `samples/badge-36x36.png` | `36x36` | 3.2 KB | 25 KB | Twitch Subscriber Badge |
| `samples/badge-18x18.png` | `18x18` | 1.0 KB | 25 KB | Twitch Subscriber Badge |

## Why Emotes Fail or Look Blurry at `28×28` / `18×18`

1. **Naive White-Background Thresholding**: Simple `RGB > 230` background strippers punch holes through eye highlights, teeth, and bright outlines while leaving a jagged 1px gray/white halo on Twitch Dark Mode (`#18181b`).
2. **Thin Line Collapse at 28px**: Strokes thinner than ~3.5% of the source canvas vanish when downsampled to `28×28` chat line height (or `18×18` for subscriber badges).
3. **25 KB Badge Ceiling**: Unoptimized 32-bit RGBA `72×72` PNGs with noisy alpha gradients easily exceed Twitch's strict 25 KB per-file subscriber badge limit.

## License

CC0 1.0 Universal (Public Domain) — free to use for OBS overlay testing, chat widget QA, and upload pipeline checks.
