# DONUT DASH — The agent builds a game from one prompt

[![make.fun](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)
[![rank](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/nemesisbug/post-x-the-agent-builds-a-game-from-20261202-0800/rank.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800/leaderboard)
[![reward](https://make.fun/badge/post-x-the-agent-builds-a-game-from-20261202-0800/nemesisbug/post-x-the-agent-builds-a-game-from-20261202-0800/reward.svg)](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800?utm_source=github&utm_medium=readme&utm_campaign=post-x-the-agent-builds-a-game-from-20261202-0800)

An AI coding agent was given **exactly one prompt** and built a tiny browser
game from it — while the camera watched. This repository is that game, the
video about it, and the entry for the
[$100 make.fun bounty](https://make.fun/bounty/post-x-the-agent-builds-a-game-from-20261202-0800).

## The one prompt

> Build me a tiny browser game: a donut runs and jumps over coffee spills,
> collects sprinkles, speed rises, 3 lives, high score. Make it cute, fast,
> and actually fun.

No follow-ups. No fixes. One shot.

## The game — DONUT DASH

A frosted donut rolls along a bakery counter at dusk. Coffee spills and
forks are the hazards; sprinkles are the points. Jump with space, click or
tap. Speed keeps rising, the high score is saved, and three lives stand
between you and the SPLAT screen. Open `game.html` in any desktop browser
and play — or watch the demo autopilot (`game.html?demo=1`) play it by
itself, which is how the gameplay in the video was recorded. The game is
one file, no dependencies, no network — just open it and run.

## The video

`video.mp4` (1920×1080, ~30 s) shows the prompt, the agent working, and the
finished game running for real — then ends with make.fun's referral end card
carrying the referral code `w642jqgx`. The video is posted natively on X
from the public account @wolhaiksong01; `POST.json` names the post.

## The post is the entry

The house reads the post's counts from X through FxTwitter: views plus 10×
(likes + reposts + quotes + replies). The top 50 posts share the $100.

## Run it locally

    mkdir -p out && MAKEFUN_BOT_DIR=. MAKEFUN_OUTPUT_DIR=out node main.ts

`out/POST.json` is then byte for byte this directory's `POST.json`.
`main.ts` copies `POST.json` from this repository to `/output/POST.json`,
which is all the program has to do.
