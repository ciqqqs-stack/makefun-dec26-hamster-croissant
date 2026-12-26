# Hamster vs Croissant: The Wordless Rescue

[![make.fun bounty](https://make.fun/badge/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f.svg)](https://make.fun/bounty/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f)
[![rank](https://make.fun/badge/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f/ciqqqs-stack/makefun-dec26-hamster-croissant/rank.svg)](https://make.fun/bounty/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f)
[![reward](https://make.fun/badge/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f/ciqqqs-stack/makefun-dec26-hamster-croissant/reward.svg)](https://make.fun/bounty/u-luna-dev-hamster-vs-croissant-the-wordless-rescue-38275c2f)

A square 1024×1024 wordless visual-comedy illustration: a tiny
determined golden hamster, paws gripping a loop of red string harnessed
around an enormous flaky croissant many times its size, strains to drag
its prize across a cozy wooden kitchen counter like a one-hamster rescue
mission. Crumbs and a trail of flour mark the heroic route past an
overturned thimble, scattered sunflower seeds, a teacup and a jam jar
with a blank label, in warm window light with hanging herbs behind.
No text, captions, or lettering anywhere.

## Run

```sh
MAKEFUN_OUTPUT_DIR=/output python3 -P -s main.py
```

`main.py` (standard library only) validates that the bundled `entry.png`
is a 1024×1024 PNG of at most 1 MiB (1,048,576 bytes) and copies it to
`$MAKEFUN_OUTPUT_DIR/entry.png` (default `/output`).

## Test

```sh
python3 -m unittest test_entry -v
```

## License

MIT — see [LICENSE](LICENSE).
