# NeGaSen: Next Gaming Sensation

A Python app that helps Steam's store team pick which games to feature on the front page.

> A course project for MIST 4600 (Computer Programming in Business) at UGA's Terry College of Business, Fall 2026. By Mohamed Abdella.

## Problem

Steam's front page has only a few spots, and the store team has to choose from thousands of games. A featured game should be loved by players, popular right now, in a genre that sells, and ideally on sale so the feature turns into purchases.

**My app helps Steam's store team decide which games to feature on the front page by finding the games players rate highest, checking which of them have the most players, finding the best-selling genres, and checking which picks are on sale right now.**

## What it does

The app answers four sub-questions with `steam_games.csv` and pandas, then combines the answers into a recommendation.

| # | Sub-question | Function | What the app tells the store team |
|---|---|---|---|
| 1 | **Ratings:** which games do players rate the highest? | `top_rated()` | The 30 best-rated games among games with at least 50,000 reviews |
| 2 | **Players:** which of them have the most players? | `most_players()` | A shortlist of the 10 top-rated games with the most players online at once (`peak_ccu`) |
| 3 | **Genres:** what genres do the best-selling games belong to? *(my own idea)* | `top_genres()` | The 5 genres with the most owners (owners stand in for sales) |
| 4 | **Deals:** which of the picks are on sale right now? *(my own idea)* | `check_deals()` | Each shortlisted game's live Steam deal from the [CheapShark API](https://apidocs.cheapshark.com/) |

**Recommendation:** each shortlisted game becomes a `FrontPagePick` object. Its `score()` method gives 1 point for a top-selling genre and 1 point for being on sale, and the app ranks the games by score, then by players online. The top 5 are saved to `front_page.csv`.

## How to run it

1. Open `NeGaSen.ipynb` in Google Colab, using the **Open in Colab** link at the top of the notebook.
2. The data loads automatically from this repository's `steam_games.csv` (its Raw link), so there is nothing to upload.
3. Click **Runtime -> Run all**. Cell 5 calls CheapShark 10 times, so it takes about 15 seconds.

No API key is needed: CheapShark is free and works without one, so nothing needs to be added to Colab Secrets. (CheapShark only asks each app to send a descriptive `User-Agent` header, which the notebook does.)

**Data:** `steam_games.csv` contains the 1,000 Steam games with the most reviews, collected March 2025. It comes from the [Steam Games Dataset on Kaggle](https://www.kaggle.com/datasets/artermiloff/steam-games-dataset) (MIT License).

**Built with:** Python, pandas, requests, the CheapShark API.

## Example output

**Sub-question 1:** top-rated games (at least 50,000 reviews), first 5 of 30

| name | pct_pos_total | num_reviews_total |
|---|---|---|
| Stardew Valley | 98 | 733,626 |
| People Playground | 98 | 258,453 |
| Hades | 98 | 255,511 |
| Vampire Survivors | 98 | 234,756 |
| Balatro | 98 | 108,031 |

**Sub-question 2:** the top-rated games with the most players (first 5 of the 10-game shortlist)

| name | pct_pos_total | peak_ccu | owners_low |
|---|---|---|---|
| Stardew Valley | 98 | 67,309 | 20,000,000 |
| Euro Truck Simulator 2 | 97 | 43,539 | 10,000,000 |
| Terraria | 97 | 30,516 | 20,000,000 |
| RimWorld | 97 | 27,679 | 5,000,000 |
| Balatro | 98 | 24,326 | 2,000,000 |

**Sub-question 3:** best-selling game: **Dota 2** (Action, Strategy, Free To Play). Top genres by total owners:

| genre | total_owners |
|---|---|
| Action | 2,379,900,000 |
| Adventure | 1,385,500,000 |
| Indie | 1,055,200,000 |
| Free To Play | 957,800,000 |
| RPG | 927,400,000 |

**Sub-question 4:** live Steam deals from the CheapShark API for the shortlist (run on Dec 1, 2026), first 5 of 10

| name | price | deal |
|---|---|---|
| Stardew Valley | 14.99 | full price |
| Euro Truck Simulator 2 | 19.99 | full price |
| Terraria | 9.99 | full price |
| RimWorld | 34.99 | 20% off |
| Balatro | 14.99 | full price |

(price is the March 2025 price from the data; deal is today's live answer from CheapShark.)

**Recommendation**

```
Feature these games on Steam's front page:
1 RimWorld: 97% positive, 27679 peak players, 20% off
2 Stardew Valley: 98% positive, 67309 peak players, full price
3 Euro Truck Simulator 2: 97% positive, 43539 peak players, full price
4 Terraria: 97% positive, 30516 peak players, full price
5 Balatro: 98% positive, 24326 peak players, full price
```

Sale prices come live from CheapShark, so they change from day to day and the ranking can change with them.

## AI Use Disclosure

- **Tools I used:** Claude (Anthropic).
- **What I asked:** I gave Claude the project guidelines, my proposal, and `steam_games.csv`. I asked it to build the notebook and README to match the guidelines.
- **What it produced:** the notebook code (the four sub-question functions, the `get_deal` helper, and the `FrontPagePick` class) and a first draft of this README. Lines that use tools we did not cover in class are marked with an `# AI helped` comment that explains them.
- **What I changed:** *[write what you changed: e.g., the review cutoff, the number of games, the wording of the text cells]*
- **What I wrote myself:** my app idea, my one sentence, and my sub-questions (from my proposal). *[add anything else you wrote]*
- **Do I understand every line?** *[Yes. I went through each function and can explain what every line does.]*
