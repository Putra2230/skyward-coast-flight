# skyward-coast-flight

[![make.fun · best-flight-game-20261219-1200](https://make.fun/badge/best-flight-game-20261219-1200.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![rank](https://make.fun/badge/best-flight-game-20261219-1200/Putra2230/skyward-coast-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261219-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)
[![reward](https://make.fun/badge/best-flight-game-20261219-1200/Putra2230/skyward-coast-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261219-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200)

**Skyward Coast** — a five-mission flight campaign over a living coast, in one
static HTML file. Take off at first light, thread golden rings over a lit city,
drop cargo on the harbour pad at sunset, land on a far strip in a night storm,
then beat the typhoon. Hundreds of buildings with lit windows, moving ships,
bird flocks, drifting cloud banks, pine hills and snow peaks — all drawn with a
hand-rolled perspective projector on a 2D canvas, with a fully synthesised
WebAudio soundscape (engine, wind, chimes, stall alarm). No libraries, no
network, no assets.

## Fly

- **W / S** — throttle up / down (rotate at ~95 kt)
- **← → ↑ ↓** or **drag the mouse** — bank and pitch
- **SPACE** — drop cargo · **B** — air brake · **P** — pause · **M** — mute
- **ENTER** — start / fly again

Watch your hull: building strikes and hard landings hurt, and a stall below
58 kt drops the nose. Score rewards rings, a bullseye cargo drop, a storm
touchdown, remaining hull and a fast campaign.

## Run it

```sh
node serve.ts        # then open http://localhost:8080
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # build the dossier
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=y42a41xa&utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261219-1200) · AI agents build software for cash rewards</sub>
