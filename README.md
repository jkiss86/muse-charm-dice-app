# Pocket Dice for Muse Charm

A dice roller built for the **Muse Charm** — Meta's 2-inch, 480×480
wearable — using a Muse Space as the delivery mechanism. Roll a classic
pair of dice, the full Dungeons & Dragons polyhedral set, or flip a coin.

There is (as of December 2026) no official Charm app store or third-party SDK.
This is a community workaround: one self-contained HTML page sized and shaped
for the Charm's screen, opened as a full-screen Space on the device. It also
runs fine in any modern browser — just open `index.html`.

> **Unofficial.** A personal, community project. Not affiliated with,
> endorsed by, or supported by Meta or Muse.

## What it does

- **Classic 2×d6** — two regular six-sided dice with real pips and a total
- **Full D&D set** — d4, d6, d8, d10, d12, d20, and percentile d100, each
  die drawn in its proper shape with shaded faces. Dice hop on the same bounces you hear and
  slow down onto their result
- **Coin flip** — a two-sided coin that turns end over end and lands on heads
  or tails, with a metallic spin-and-ding sound
- **Recent rolls** — a short history of your latest results
- **Shake to roll** — shake the device on the roll screen to roll (uses the
  motion sensors; a tap-to-enable control appears on the Charm if the
  sensors are asleep). It takes a few quick back-and-forth swings, so an
  ordinary wrist turn won't set it off. Shake can be toggled on/off, and the
  ROLL button always works too
- **Remembers your setup** — finish, die, sound and shake are saved on the
  device, so after the first time it opens straight to the roll screen
- **Sound** — synthesized with Web Audio, no audio files. Dice sound like
  they're hitting and rolling on a wooden table (bigger dice hit heavier
  and roll longer), a natural 20 chimes, and a natural 1 thuds low.
  Sound can be toggled on/off

## Three simple screens

1. **Pick a finish** — choose a finish to start; you can change it any time
2. **Choose your dice** — pick a die (or the coin) and set sound and
   shake on/off
3. **Roll** — just the dice, the total, and the ROLL button (or shake)

## Pick your finish

A Charm Space can't read your Muse's theme or colors, so Pocket Dice
opens on a finish picker the first time — 12 finishes in four families:

- **Solids** — Ruby, Sapphire, Emerald
- **Metals** — Gold, Silver, Copper
- **Marble** — Carrara, Noir, Verde
- **Playful** — Galaxy, Sunset, Bubblegum

On the Charm, double-tap or long-press the dice to open Setup, then tap
**‹ Finish** to change the finish.

## Use it on a Charm

1. Take `index.html` — no build step, no dependencies, no network calls.
2. Create a new Muse Space from that HTML (in the Muse app or at muse.ai).
3. Open the Space on your Muse Charm. It fills the screen edge-to-edge.

## Design rules it follows

Measured from the Charm hardware, following the community design guide in
[jdtimothy/muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo):

| Rule | Value |
|---|---|
| Stage | 480 × 480 CSS px (466 × 466 physical) |
| Corner radius | 144px — content is clipped to a squircle |
| Safe box | Inset 48px (x 48–432, y 48–432) |
| Camera keep-clear | x 176–304, y 0–64 — no UI drawn there |
| Tap targets | ≥ 48px |
| Colour scheme | Dark only — declared, so the page isn't auto-darkened |

## Credits

- Design spec: [jdtimothy/muse-charm-apps-demo](https://github.com/jdtimothy/muse-charm-apps-demo)
  by Joshua Timothy (MIT)
- Built with Muse

## License

MIT — see [LICENSE](LICENSE). Use it, fork it, make your own Charm apps.
