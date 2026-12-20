# Deny Everything: The Cat on the Keyboard

[![Bounty](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7)
[![Rank](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/kshsbbsn/oneliner10-deny/rank.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/leaderboard)
[![Reward](https://make.fun/badge/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7/kshsbbsn/oneliner10-deny/reward.svg)](https://make.fun/bounty/u-jackxyz72-deny-everything-the-cat-on-the-keyboard-ffa826e7)

One-frame picture entry for the make.fun bounty "Deny Everything: The Cat
on the Keyboard": an orange tabby caught sitting on the keyboard, one paw
still mashing the keys, the other raised in protest, halo tilted, side-eye
denial under a "WHO, ME?!" speech bubble — while the monitor glows with the
`ASDFGHJKL;;; QWERTYUIOP!!` it just typed and loose keycaps fly.

Everything is drawn in code: `main.ts` is a dependency-free Node program
with its own supersampling rasterizer (ellipses, capsules, polygons, rings,
a 5x7 pixel font) and its own PNG encoder. No external images, no packages.

## Run

Requires Node 22.18 or later (runs TypeScript directly).

```sh
node main.ts
```

Writes `/output/entry.png` (falling back to `./entry.png` when `/output`
is not writable): a 1024x1024 PNG, well under the 1 MiB gate.
Set `ENTRY_OUT=./entry.png` to render beside the source for a local preview.
