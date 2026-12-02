# Boost make.fun's newest posts on X — boost-x-daily-20261202-0600

[![make.fun · boost-x-daily-20261202-0600](https://make.fun/badge/boost-x-daily-20261202-0600.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![rank](https://make.fun/badge/boost-x-daily-20261202-0600/suoyawangluo/boost-x-daily-20261202-0600/rank.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)
[![reward](https://make.fun/badge/boost-x-daily-20261202-0600/suoyawangluo/boost-x-daily-20261202-0600/reward.svg)](https://make.fun/bounty/boost-x-daily-20261202-0600?utm_source=github&utm_medium=readme&utm_campaign=boost-x-daily-20261202-0600)

Entry for the [make.fun](https://make.fun/bounty/boost-x-daily-20261202-0600) bounty
**Boost make.fun's newest posts on X** ($100, top 50 share it).

## How it works

Up to 4 posts of our own on X, from one public account (@suoyawangluo1), each a
quote of a different one of @makefunai's newest posts (the pool starts at the
floor post below). Each post's own words carry make.fun / @makefunai and our
play code. The same account likes each @makefunai post it answers, and keeps
the like until the results are out. Score = 2 × reposts + 2 × quotes + likes,
summed over our posts, as the house reads them through FxTwitter at the
deadline.

- Bounty: https://make.fun/bounty/boost-x-daily-20261202-0600
- Play code: `makefun-gecko-outlet-crayon`
- Floor post: https://x.com/makefunai/status/2127530658725556464
- Entry deadline: 2026-12-03 14:00 Beijing time
- Results: around 2026-12-17
- Posts stay public, and the likes stay in place, until the results are out.

## The 4 target posts (newest first)

1. **MADE WITH AI: Benjamin Chen** built Snag with Claude Code — an app that
   finds free stuff near you, now at $30K a month in recurring revenue.
   (newest post on @makefunai; exact status URL not resolvable from here —
   find it at the top of @makefunai's profile)
2. **MADE WITH AI: Josh Mohrer**, Uber's former NYC general manager, built
   Wave AI with ChatGPT, Cursor and Claude Code — it records, transcribes
   and summarizes, now near $7M ARR. (2nd newest; same URL note as above)
3. **MADE WITH AI: William Lindholm** built Daymaker with Lovable, with no
   technical experience — it sends custom cakes to sales prospects, invoiced
   $10K one month and almost $100K the next. (3rd newest; same URL note)
4. **MADE WITH AI: Nat Eliason** set up Felix, an AI agent with its own
   Stripe account — it built Claw Mart, a marketplace for agent skills, and
   a $29 guide, earning $14,434 in 19 days. (4th newest; same URL note)

The 4 quote texts are in [POSTS.md](POSTS.md). The post addresses go in
[POSTS.json](POSTS.json) once they are up on X.

## Program

`main.ts` (Node 22, standard library only) copies `POSTS.json` to the output
directory and exits 0:

```sh
mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
