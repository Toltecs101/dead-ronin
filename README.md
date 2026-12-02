# DEAD RONIN

**Slash. Dash. Survive.** A bloody arcade pixel-art zombie game starring a samurai. Runs in any modern browser on desktop or phone.

### [▶ Play it free](https://toltecs101.github.io/dead-ronin/) · [Watch the trailer](media/trailer.mp4)

![DEAD RONIN gameplay](media/gameplay.gif)

## The game

Survive endless waves of the dead on a lantern-lit street at night.

- **Blade work:** a three-hit slash combo, a dash that cuts through crowds, and a crimson wave that slices down a lane
- **Blood arts:** a red bloodlust aura, a screen-clearing nuke, and **MOONFALL**, the ultimate you charge by killing
- **The horde:** runners, spitters, bloaters and brutes, plus an **Oni** demon boss every fifth wave
- **Pickups:** sushi to heal, rage for an instant bloodlust, and nukes
- An announcer that calls your multi-kills and combos, from *Double kill!* to *Legendary!*

## Controls

| Action | Keyboard and mouse | Phone (held sideways) |
| --- | --- | --- |
| Move / aim | `WASD` / mouse | Left thumb / right thumb |
| Slash (3× combo) | Click | SLASH |
| Dash | `Space` | DASH |
| Blood aura | `E` | AURA |
| Crimson wave | `Q` or right-click | WAVE |
| Nuke / Moonfall | `F` / `R` | NUKE / MOON |
| Pause · sound · voice | `Esc` · `M` · `V` | II · SND |

## Run it yourself

The whole game is a single file: [`play/index.html`](play/index.html). Download it and open it in a browser. There's no build step, no dependencies and no server needed.

- Rendering: HTML5 canvas at a low internal resolution, scaled up with crisp pixels
- Audio: every note of music and every sound effect is synthesized live with WebAudio; the announcer lines are one packed MP3
- Sprites and the bitmap font are packed into the file as data

Handy URL options for testing: `?seed=123` (repeatable runs), `?wave=5` with `?auto=1` (jump straight to a wave), `?mute=1`, `?hud=0`, and `?bot=1` (let the built-in pilot play).

## Repo layout

```
index.html        landing page (GitHub Pages)
play/index.html   the game
media/            trailer, poster and gameplay GIF
```

## Contributing

Forks, mods and pull requests are welcome. Open an issue if you find a bug or have an idea.

## License

[MIT](LICENSE). Made by **VOIDMONKX**, built with Claude.
