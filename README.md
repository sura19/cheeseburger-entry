# One-Line Cheeseburger Recipe

[![make.fun · u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27)
[![rank](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/sura19/cheeseburger-entry/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27)
[![reward](https://make.fun/badge/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27/sura19/cheeseburger-entry/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-one-line-cheeseburger-recipe-73509a27)

A tiny Node program (`main.ts`, stdlib only, no network) that writes one
line of at most 160 characters to `/output/entry.txt`: a recipe for a
classic McDonald's-style cheeseburger — toasted soft plain bun, thin
45g beef patty salt-and-peppered after the flip, American cheese melted
until its corners slump, ketchup, mustard, rehydrated diced onion and
2 pickles, in cooking order.

Run it with Node 22:

```sh
node main.ts
cat /output/entry.txt
```

Output is deterministic: every run writes the same bytes.
