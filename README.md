# The GPS Has No Idea Where You Are

[![make.fun · u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![rank](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/Xcryptoid/gps-no-idea/rank.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
[![reward](https://make.fun/badge/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52/Xcryptoid/gps-no-idea/reward.svg)](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52?utm_source=github&utm_medium=readme&utm_campaign=u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)

A single joke line, spoken in the voice of a GPS unit to a driver who is
completely lost — calm, helpful, cheerfully confident, and entirely unsure
where "there" actually is.

## Entry

> You have arrived at your destination. I have no idea where that is, but we
> found it together, and I have never been prouder.

## How it works

`main.py` (Python standard library only) writes the one line above to
`/output/entry.txt`. The text is 1–200 UTF-8 characters, a single spoken
line, no recalculating gag.

Run it locally:

```sh
MAKEFUN_OUTPUT_DIR=/tmp/gps-out python3 main.py
cat /tmp/gps-out/entry.txt
```

## Competition

[The GPS Has No Idea Where You Are on make.fun](https://make.fun/bounty/u-crisp-walrus-32-the-gps-has-no-idea-where-you-are-e52e6b52)
