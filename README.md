# 🎵 Spotify Music Analysis Dashboard  

## Overview  
This project is all about **turning raw Spotify data into meaningful insights**.  

I built a pipeline that:  
1. Pulls real music data from the **Spotify Web API** using Python scripts  
2. Stores it neatly in a **SQLite database**  
3. Connects that data to **Power BI** for an interactive dashboard  

The dashboard lets you explore trends in **track popularity, artist performance, audio features**, and **genre dominance** — all in one place.  

---

## Spotify API Data Endpoints Used  
The data is pulled from the following **Spotify Web API** endpoints:  

- **Get Track Details** → `/v1/tracks/{id}`  
  Retrieves metadata like track name, artist(s), album, release date, and popularity score.  

- **Get Artist Details** → `/v1/artists/{id}`  
  Fetches artist name, genres, and popularity.  

- **Get Several Audio Features** → `/v1/audio-features`  
  Provides track attributes such as:  
  - danceability  
  - energy  
  - speechiness  
  - acousticness  
  - instrumentalness  
  - liveness  
  - valence  
  - tempo  

- **Search** → `/v1/search`  
  Used to find tracks, artists, or albums by name or keyword.  

---

## Features   
- **Top Artists & Tracks** – Dynamic leaderboards  
- **Audio Feature Analysis** – Compare danceability, energy, tempo, and more  
- **Genre Insights** – Find out which genres are dominating right now  
- **Interactive Filters** – Explore by genre, artist, or time period  

---

## How It Works  
**Step 1 – Extract**  
Python scripts call the **Spotify Web API** using `spotipy` to fetch:  
- Track details  
- Artist details & genres  
- Audio features  

**Step 2 – Load**  
The data is stored in a **SQLite database** for easy querying.  

**Step 3 – Transform & Visualize**  
Data cleaning and transformations are done with Pandas and SQL queries.  
Power BI connects directly to SQLite for interactive visualization.  

---

## Tech Stack  
- **Data Extraction** – Python, Spotify Web API, Spotipy  
- **Data Storage** – SQLite  
- **Data Processing** – Pandas, SQL  
- **Visualization** – Power BI  

---

## Example Insights  
- High **danceability + energy** often means higher popularity  
- **Pop** consistently dominates, but niche genres like Lo-fi are steadily growing
