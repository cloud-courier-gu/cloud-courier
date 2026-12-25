# Cloud Courier 云端快递员

A browser mini-game for the **Cloud9 x JetBrains: Sky's The Limit Hackathon 2026** (Category 3: Event Mini Game).

Demo (after deploy): https://wec.loc.cc (Cloudflare Pages, custom domain)

## Inspiration

The theme is "Sky's the Limit". Instead of yet another endless flyer, Cloud Courier
gives the sky a job: you are a small cloud courier delivering packages between
floating islands, racing a 90-second clock while the wind helps you or fights you.

## What it does

- 90-second rounds: pick up packages at the post office island and deliver them
  to the glowing target island
- Fly with arrow keys / WASD, or touch-drag on mobile
- Wind bands speed you up downwind and slow you upwind
- Storm clouds and birds knock you off course and cost points
- Combo deliveries and speed bonuses, pause, WebAudio sound effects with mute,
  HUD (time / score / delivered / best / target / wind), and an end-of-round
  summary screen with a play-again button
- Bilingual (Chinese / English) start screen

## How we built it

- Pure front-end: one self-contained `index.html` (HTML5 Canvas + JavaScript),
  no server, no build step, no external assets
- Built with JetBrains tools: code written and debugged in **WebStorm**
  (JetBrains All Products Pack), with **Junie** (JetBrains AI) assisting on
  game logic and tuning. Opening this folder in WebStorm generates the
  `.idea` project folder; Junie session traces live in `.junie`.
- AI tools used: JetBrains AI (Junie) for code assistance; no AI-generated art
  or audio — all visuals are drawn in code and all sounds are synthesized
  with WebAudio.

## How to run

Open `index.html` in any modern browser, or serve the folder with any static
host (Cloudflare Pages, GitHub Pages, Netlify).

## What's next

- Persistent best score with `localStorage`
- More island layouts and a daily-challenge seed
- Touch joystick polish for small screens

## License

MIT — see [LICENSE](LICENSE).
