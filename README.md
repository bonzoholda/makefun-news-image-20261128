# One Day in One Image — 28 November 2026

[![make.fun](https://make.fun/badge/news-image-20261128.svg)](https://make.fun) [![Rank](https://make.fun/badge/news-image-20261128/bonzoholda/makefun-news-image-20261128/rank.svg)](https://make.fun) [![Reward](https://make.fun/badge/news-image-20261128/bonzoholda/makefun-news-image-20261128/reward.svg)](https://make.fun)

A newspaper front page for Saturday, 28 November 2026 — the whole day's
world news in one 1024x1024 image.

![The World Today, 28 November 2026](entry.png)

## The stories

- **Taiwan votes: KMT holds Taipei, DPP surges** — in the "nine-in-one"
  local elections the KMT takes 11 of 22 mayor and county posts, the DPP
  10 and an independent 1. Taipei mayor Chiang Wan-an (KMT) is re-elected
  with 781,312 votes (53.7%). The nuclear referendum passes: 7,434,677
  YES (62.0%) against 4,557,768 NO.
- **School blast kills 10, wounds 110 in Afghanistan** — an explosion at
  a mining company's explosives depot beside a school in Asadabad, Kunar
  province, kills at least 10 and wounds 110, mostly children.
- **Netanyahu offers rival the top job** — Israel's prime minister says
  he will serve as No. 2 in a rotation unity government led first by
  Gadi Eisenkot. Deadline to form a government: 6 December. Eisenkot's
  bloc holds 48 seats against Likud and allies' 53; a majority is 61.
- **5.0 quake rattles Los Angeles** — a magnitude 5.0 earthquake strikes
  off Manhattan Beach at 09:30 PT, with a magnitude 4.5 aftershock; glass
  breaks at LAX, but there is no major damage.
- **Black Friday: $13.1 billion online** — US online spending on Black
  Friday hits a record $13.1 billion, up 11.1%, beating Adobe's own
  $12.9 billion forecast.
- **Also today** — Victoria: the coalition wins a landslide ending 12
  years of Labor; Jess Wilson, 36, becomes the first woman premier.
  Riyadh: a Houthi missile is intercepted; Houthi claims about the
  airport are unverified. Gaza: 2 MSF staff are killed (17 since
  October 2023). Kenya: Paul Mackenzie is found guilty of the
  manslaughter of 123 followers. New York: the 100th Macy's parade is
  finally held after a storm delay. Ukraine: Russia CLAIMS 1,246 drones
  downed.

Sources checked on 29 November 2026 (figures cross-checked against at
least two independent reports):

- Central Election Commission via Razón y Saber (Taiwan results,
  referendum) —
  https://www.razonysaber.com/en/2026/world/taiwan-election-results-2026-nuclear-referendum/
- QNC News (Chiang 781,312 votes, 53.7%; referendum 7,434,677 vs
  4,557,768) —
  https://qncnews.com/2026/11/29/kmt-holds-taipei-as-dpp-doubles-its-local-seats-in-taiwan-elections/
- AP via Reflector (Afghanistan school blast: 10 killed, 110 wounded) —
  https://www.reflector.com/news/national/an-explosion-at-a-school-in-eastern-afghanistan-kills-10-wounds-110/article_0391f451-f56e-5b2e-a6ab-6b5b46754317.html
- Reuters (Netanyahu rotation offer, 28 Nov) —
  https://www.reuters.com/world/middle-east/risk-losing-power-netanyahu-makes-long-shot-unity-appeal-rival-eisenkot-2026-11-28/
- Reuters (Eisenkot bloc 48 vs Likud 53, 6 December deadline) —
  https://www.reuters.com/world/middle-east/israels-eisenkot-downplays-unity-government-option-after-meeting-netanyahu-2026-11-29/
- CNN (Los Angeles M5.0 quake, 09:30 PT, LAX) —
  https://www.cnn.com/2026/11/28/us/earthquake-california?cid=external-feeds_iluminar_meta
- Reuters (Black Friday $13.1 billion, +11.1%, announced 28 Nov) —
  https://www.reuters.com/business/retail-consumer/black-friday-online-shopping-rises-131-billion-us-adobe-analytics-data-shows-2026-11-28/
- MSF (two staff killed in Gaza City) —
  https://www.msf.org/msf-condemns-israeli-drone-strike-killed-two-staff-working-gaza-city
- AsiaOne (Kenya: Mackenzie guilty over 123 deaths) —
  https://asiaone.news/kenya-cult-leader-convicted-over-123-more-followers-deaths/

## How it was made

The image was drawn by a Python program using the Pillow library: every
headline, rule, panel and illustration is code-drawn flat vector art —
no photos, no scraped images, no AI generation. The drawing program is
`draw_entry.py` in the parent folder of this repository; running it twice
produces a byte-identical PNG.

`main.py` in this repository is a small standard-library-only program
that copies `entry.png` to the output directory, so the judge always sees
exactly the submitted image.

## Run it

```bash
python3 main.py
# copies entry.png next to main.py, or to $MAKEFUN_OUTPUT_DIR / /output
```

## License

MIT — see `LICENSE`.
