# NeGaSen: Next Gaming Sensation

A Python app that helps Steam's store team pick which games to feature on the front page.

> A course project for MIST 4600 (Computer Programming in Business) at UGA's Terry College of Business, Fall 2026. By Mohamed Abdella.

## Problem

Steam's front page has only a few spots, and the store team has to choose from thousands of games. A featured game should be loved by players, popular right now, in a genre that sells, and ideally on sale so the feature turns into purchases.

**My app helps Steam's store team decide which games to feature on the front page by finding the games players rate highest, checking which of them have the most players, finding the best-selling genre, and checking which picks are on sale right now.**

## What it does

The app answers four sub-questions with `steam_games.csv` and pandas, then combines the answers into a recommendation.

1. **Which games do players rate the highest?** `top_rated()` keeps games with at least 50,000 reviews and sorts them by percent positive reviews. It returns the top 30.
2. **Which of them have the most players?** `most_players()` sorts those 30 games by peak players online at once (`peak_ccu`) and keeps the top 10 as a shortlist.
3. **What genre do the best-selling games belong to?** *(my own idea)* `top_genres()` splits each game's genres, adds up owners per genre (owners stand in for sales), and returns the top 5 genres.
4. **Which of the picks are on sale right now?** *(my own idea)* `check_deals()` sends each shortlisted game's `appid` to the [CheapShark API](https://apidocs.cheapshark.com/) and returns its Steam sale price and percent off.

**Recommendation:** the `FrontPagePicker` class runs all four functions. It gives each shortlisted game a point for being in a top-selling genre and a point for being on sale, then ranks the games by score and by players online.

## How to run it

1. Open `NeGaSen.ipynb` in Google Colab, using the **Open in Colab** link at the top of the notebook.
2. The data loads automatically from this repository's `steam_games.csv` (Raw link). If you upload `steam_games.csv` to Colab's Files panel, the notebook uses that copy instead.
3. Click **Runtime -> Run all**.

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

| genre | total_owners | games |
|---|---|---|
| Action | 2,379,900,000 | 627 |
| Adventure | 1,385,500,000 | 425 |
| Indie | 1,055,200,000 | 429 |
| Free To Play | 957,800,000 | 189 |
| RPG | 927,400,000 | 269 |

**Sub-question 4:** live Steam prices from the CheapShark API for the shortlist (run on Dec 1, 2026)

| name | on_sale | sale_price | percent_off |
|---|---|---|---|
| Stardew Valley | No | 14.99 | 0 |
| Euro Truck Simulator 2 | No data | | |
| Terraria | No | 9.99 | 0 |
| RimWorld | Yes | 27.99 | 20 |
| Balatro | No | 14.99 | 0 |

("No data" means CheapShark did not answer in time; the app keeps running.)

**Recommendation**

```
NeGaSen recommends featuring these games on Steam's front page:

1. RimWorld (97% positive reviews, 27,679 peak players, top-selling genre, on sale now)
2. Stardew Valley (98% positive reviews, 67,309 peak players, top-selling genre)
3. Euro Truck Simulator 2 (97% positive reviews, 43,539 peak players, top-selling genre)
4. Terraria (97% positive reviews, 30,516 peak players, top-selling genre)
5. Balatro (98% positive reviews, 24,326 peak players, top-selling genre)
```

Sale prices come live from CheapShark, so they change from day to day and the ranking can change with them.

## AI Use Disclosure

- **Tools I used:** Claude (Anthropic).
- **What I asked:** I gave Claude the project guidelines, my proposal, and `steam_games.csv`. I asked it to build the notebook and README to match the guidelines.
- **What it produced:** the notebook code (the four sub-question functions, the `get_steam_deal` helper, and the `FrontPagePicker` class) and a first draft of this README.
- **What I changed:** *[write what you changed: e.g., the review cutoff, the number of games, the wording of the text cells]*
- **What I wrote myself:** my app idea, my one sentence, and my sub-questions (from my proposal). *[add anything else you wrote]*
- **Do I understand every line?** *[Yes. I went through each function and can explain what every line does.]*
