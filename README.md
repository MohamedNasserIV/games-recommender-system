# 🎮 Steam Games Recommender

An end-to-end recommender for Steam games: pick a game and get 10 similar ones with cover art, served by a Dockerized FastAPI backend and a Streamlit UI.

**Live demo:** https://mohamednasseriv-games-recommender-system-appui-6qxw6z.streamlit.app/
**API docs:** https://games-recommender-system-g3n2.onrender.com/docs

> The free hosting sleeps when idle, so the first request can take about a minute.

![App screenshot](Screenshots/Streamlit/App.PNG)

## What it does
Type the name of a game you like and the app returns 10 similar games with their Steam covers. Three approaches were built and compared (content-based, popularity-based and hybrid). The deployed app uses the content-based model because it personalizes results to the game you pick.

## Pipeline
1. **Data collection:** Collected 167,139 app IDs from the Steam Web API using pagination, then fetched store details for 10,500 games as a sample so the rest of the project could move at a reasonable pace. Progress was saved in checkpoints so a crash didn't lose the data.
2. **SteamDB attempt:** I also tried scraping user tags from SteamDB. Plain `requests` got a 403, and Selenium with BeautifulSoup loaded pages at first, but SteamDB then rate-limited my IP. I dropped it and used only Steam's own APIs.
3. **Cleaning and EDA:** Filled missing `Supported_Languages` with the mode, filled missing developers and publishers with "Unknown", set free games' price to 0, dropped the mostly empty Metacritic column and the few rows missing key fields, and converted prices and dates to proper types. The final dataset has 10,249 games. Nine visualizations cover prices, recommendations, releases per year, genres, categories and developers.
4. **SQL analysis:** Loaded the data into SQLite and wrote queries with `GROUP BY`, `HAVING`, `ORDER BY` and `LIMIT`, such as top developers by number of games and average price and total recommendations per release year.
5. **Models:** Built content-based, popularity-based and hybrid recommenders and compared them on coverage and diversity.
6. **Serving:** FastAPI backend in Docker, deployed on Render, with a Streamlit UI on Streamlit Community Cloud.

## Models
- **Content-based:** For each game, genre, category, description, developer and publisher are combined into one text "soup". TF-IDF turns each soup into a vector of word-importance scores, and cosine similarity measures how close two games are. The 10 closest games are returned.
- **Popularity-based:** Takes a genre, keeps the games whose genre contains it, sorts them by number of recommendations, and returns the top 10. It isn't personalized to a specific game.
- **Hybrid:** Takes the 20 most similar games from the content-based model, then sorts them by number of recommendations and returns the top 10, so results are both similar and well known.

## Evaluation
| Model | Coverage | Avg diversity (unique genre combinations out of 10) |
|---|---|---|
| Content-based | 100% | 7.04 |
| Hybrid | 100% | 6.93 |
| Popularity-based | 100% | 6 (Action only) |

All three models can produce recommendations for every game, and content-based and hybrid have almost the same diversity. The popularity-based score comes from a single genre, so it isn't directly comparable. I deployed the content-based model because it recommends based on the game you actually picked.

## Limitations and what I learned
- Skipped collaborative filtering, because Steam provides no data on which users played which games.
- Content-based results lean toward one developer: Counter-Strike returned mostly Valve games because developer and publisher are part of the text soup.
- The first version built a full 10k × 10k similarity matrix (about 840 MB). I changed it to compute one similarity row per request so it fits on free hosting.
- Next steps: add a searchable game list so users don't have to type exact names, lower the weight of developer and publisher, and add user tags.

## Run locally
```bash
git clone https://github.com/MohamedNasserIV/games-recommender-system.git
cd games-recommender-system
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

The UI calls the live API by default:
```bash
streamlit run app/ui.py
```

To use a local API instead, run it and change `API_URL` in `app/ui.py` to `http://127.0.0.1:8000`:
```bash
python -m uvicorn app.main:app --reload
```

With Docker (Docker Desktop must be running):
```bash
docker build -t games-recommender .
docker run -p 8000:8000 games-recommender
```
Then open `http://127.0.0.1:8000/docs`.