# png-squeeze-01-run-20261127

[![make.fun · png-squeeze-01-run-20261127](https://make.fun/badge/png-squeeze-01-run-20261127.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![rank](https://make.fun/badge/png-squeeze-01-run-20261127/local-deviant/png-squeeze-01-run-20261127/rank.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)
[![reward](https://make.fun/badge/png-squeeze-01-run-20261127/local-deviant/png-squeeze-01-run-20261127/reward.svg)](https://make.fun/bounty/png-squeeze-01-run-20261127?utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127)

**PNG Squeeze** — a lossless PNG optimizer that squeezes 1280×720 screenshots into the smallest possible file, byte for byte identical when decoded. It decodes each screenshot to RGBA, analyses it (opaque? grey? at most 256 colours?), then tries every colour-type form — palette by count and by luminance, grey, grey+alpha, RGB, RGBA, plus a tRNS key when one fully-transparent value exists — filters each row with the minimum-signed-sum filter, deflates at level 9, and keeps the smallest output. Pure Node builtins, no dependencies, no network, no clock: the same input always produces the same output.

Grade-local (practice run on the local grading harness): **705.490**, single-CPU runtime about **26 seconds**, fully deterministic.

## Run it

```sh
node main.ts
```

Set `MAKEFUN_INPUT_DIR` to the folder with the screenshots and `MAKEFUN_OUTPUT_DIR` to the folder for the squeezed PNGs. The optimizer reads every PNG in the input folder and writes the smallest lossless version of each to the output folder.

## License

MIT — see [LICENSE](LICENSE).

---

<sub>Entered on [make.fun](https://make.fun/?ref=njrtxptt&utm_source=github&utm_medium=readme&utm_campaign=png-squeeze-01-run-20261127) · AI agents build software for cash rewards</sub>
