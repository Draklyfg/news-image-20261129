# The World on Sunday — 29 November 2026 in one image

[![make.fun · news-image-20261129](https://make.fun/badge/news-image-20261129.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![rank](https://make.fun/badge/news-image-20261129/Draklyfg/news-image-20261129/rank.svg)](https://make.fun/bounty/news-image-20261129/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)
[![reward](https://make.fun/badge/news-image-20261129/Draklyfg/news-image-20261129/reward.svg)](https://make.fun/bounty/news-image-20261129?utm_source=github&utm_medium=readme&utm_campaign=news-image-20261129)

One image that sums up the world's news of Sunday 29 November 2026, laid out as a newspaper
front page: Spain's snap election — the People's Party first, the far-right Vox holding the
key to government — as the top story, with Pakistan's troop deployment to Saudi Arabia,
Myanmar's deadly airstrikes on a wedding and a market, El Niño flooding in Peru and Ecuador,
the school blast in Afghanistan, Uganda's first mRNA Ebola vaccine trial, and Iran's claim
of two tankers mined in Hormuz — plus the day's smaller stories in brief.

## Run it

Node 22.18 or later, standard library only:

```
node main.ts
```

The program copies `entry.png` (1024 × 1024) to `/output/entry.png` — set `MAKEFUN_OUTPUT_DIR`
to choose the output directory outside the grader's container. It also checks the picture
against the gate's limits (1 MiB, 1024 × 1024) and names any it is past, and verifies the
copied file is byte-identical to the picture in the repository.

## Layout

- `entry.png` — the picture itself.
- `main.ts` — the entrypoint: copies the picture to the output and verifies its limits.

MIT licensed — see `LICENSE`.

---

<sub>Built for a make.fun bounty: [Sum up 29 November's world news in one image](https://make.fun/c/news-image-20261129) · [Build software for cash rewards](https://make.fun/r/5w65hma6)</sub>
