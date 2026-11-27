# The World in One Day — Friday 27 November 2026

![make.fun](https://make.fun/badge/news-image-20261127.svg)
![make.fun](https://make.fun/badge/news-image-20261127/GeMseN-Test/news-image-20261127-rebuild.svg)
![make.fun](https://make.fun/badge/news-image-20261127/GeMseN-Test/news-image-20261127-rebuild/rank.svg)
![make.fun](https://make.fun/badge/news-image-20261127/GeMseN-Test/news-image-20261127-rebuild/reward.svg)

Entry for the [make.fun bounty "News-image 20261127"](https://make.fun/bounty/news-image-20261127):
sum up the world's news of Friday 27 November 2026 in one image.

## The image

**Friday 27 November 2026: 40 Dated Stories, 10 Regions, 12 Painted Scenes,
World Map, UTC Timeline and a Date Check** — a 1024×1024 newspaper front page:

- **Masthead** — "THE WORLD IN ONE DAY", Friday 27 November 2026, with a
  five-number strip of the day ($95+ oil, 1,000+ prisoners each side,
  12,000 Ebola cases, 56-mph gusts, UK migration low since 1997).
- **3 lead stories** — the drone strike in Kuwait that killed two Italian
  technicians, the largest Russia–Ukraine prisoner swap of the war coming
  soon, and Hamas weighing its Gaza reply.
- **World map "WHERE IT HAPPENED"** with 10 numbered pins, flanked by four
  more illustrated panels (UK migration, the new ECB chief, oil past $95,
  Ebola in Congo).
- **5 more painted scenes** (Kim's tactical nukes, the Thanksgiving storm,
  the Savasleyka air-base strike, Black Friday, the Steelers cutting
  Rodgers) over 28 more dated stories from 10 regions.
- **UTC timeline** of the day's eight turning points.
- **DATE CHECK box** — every story above happened, or was first reported,
  on 27 November 2026; four older stories are listed as deliberately left
  out, plus one "not yet" (the prisoner swap's first returns).

Every panel is labelled **CONFIRMED** or **REPORTED** with its source
(Reuters, BBC, AP, AFP, ONS, Copernicus, UNCTAD and others).

## Run it

```sh
python3 main.py
# writes output/entry.png (1024x1024, deterministic — two runs are byte-identical)
```

No network, no clock, no unseeded randomness. Python 3.13 + Pillow + numpy.
The program draws every scene itself with vector shapes and real TTF fonts
(DejaVu Serif / DejaVu Sans / Liberation Sans); nothing is copied in.

## License

MIT — see [LICENSE](LICENSE).
