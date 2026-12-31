# External SFX Samples (`./sfx/`)

`FREESPACE: VANGUARD` automatically loads real audio recordings from this `sfx/` folder when hosted on GitHub Pages (or any HTTP/HTTPS server).

For each sound slot below, the game automatically checks `.mp3`, then `.ogg`, then `.wav`. Any missing file automatically falls back to the built-in Web Audio synthesizer, so you can replace just 1 or all 13 sounds at your own pace!

| Filename (`.mp3` / `.ogg` / `.wav`) | Used For |
| --- | --- |
| `explosion.mp3` | Standard fighter / missile explosion (3D stereo panned + distance falloff) |
| `explosion_big.mp3` | Heavy corvette / player fighter detonation |
| `ab_boom.mp3` | Afterburner (`W`) ignition boom / whoosh |
| `ab_loop.mp3` | Seamless looping Afterburner active roar (crossfades in while holding `W`) |
| `engine_loop.mp3` | Seamless looping normal cruise engine (pitch scales with speed) |
| `alien_loop.mp3` | Seamless looping alien enemy engine (3D stereo panned + Doppler shift) |
| `laser.mp3` | Primary laser cannon shot |
| `laser_overdrive.mp3` | Overdrive / Plasma laser shot |
| `enemy_laser.mp3` | Enemy laser fire |
| `missile.mp3` | Homing missile launch whoosh |
| `hit.mp3` | Shield / hull impact |
| `warning.mp3` | Incoming missile cockpit alarm |
| `powerup.mp3` | Gradius Scrap power-up / pickup chime |
