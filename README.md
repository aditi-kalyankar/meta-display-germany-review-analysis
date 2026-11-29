
# What German owners say about Meta's AI glasses

Part of my product marketing case study on launching Meta Ray-Ban Display in Germany:
[Read the full case study](https://aditi-kalyankar.github.io/meta-display.html)

## What I did
- Collected 1,225 German Google Play reviews of the Meta AI app, the companion app all Meta glasses need
- Filtered to the 91 reviews about the glasses
- Tried keyword tagging first, then read and coded the 49 most recent reviews by hand,
  because keywords misread German words (e.g. "laden" matched "herunterladen")

## What I found
- 41% of recent reviews: glasses won't connect, or stop working after an update
- 0 complaints about filming other people
- Owners care about reliability and features in Germany, not privacy

## Limits
Small sample, Google Play only, and no reviews of the Display model yet.

Tools: Python, pandas, google-play-scraper, matplotlib (Google Colab)

## Note on the numbers
The notebook shows my first keyword-based pass. The final results come from
reading and coding the 49 most recent reviews by hand:

| Theme | Share of reviews |
|---|---|
| Won't connect, or breaks after update | 41% |
| Photo and video transfer | 20% |
| Germany gets less | 18% |
| App links fail, closed system | 18% |
| Cluttered app, AI feed | 16% |
| Filming other people | 0% |
