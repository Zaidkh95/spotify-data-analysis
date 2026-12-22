# What Makes a Song Successful? Spotify Tracks Analysis

A data analysis project that looks at 200 songs to see which genres, artists and song features go with more streams and higher popularity. The goal is to turn the results into simple advice for a music business.

**Dataset:** Spotify tracks file from the course. 200 songs, 50 artists, 10 genres, 11 columns.
**Main result:** Pop and Hip-Hop have 67.6% of all streams.
**Streams vs popularity (Spearman):** 0.79 · **Strongest sound feature vs popularity:** Danceability, only 0.23

## 1. Business questions

1. What are the 10 most popular songs?
2. What are the 10 most listened songs?
3. Who are the 10 most listened artists?
4. Which genres do these top artists get their streams from?
5. Which genres have the most streams?
6. How does popularity change from one genre to another?
7. How long are the songs?
8. Does the sound of a song affect its success?
9. Are streams and popularity related?
10. Do artists with more songs get more streams?

## 2. Data

| Item | Value |
|---|---|
| Rows | 200 (one song per row) |
| Text columns | Track, Artist, Album, Genre |
| Sound features | Duration (min), Tempo (BPM), Energy, Danceability, Loudness (dB) |
| Success measures | Popularity (score), Streams (M) |
| Missing values | None |
| Duplicate songs | None |

## 3. Data cleaning

| Check | Result | Decision |
|---|---|---|
| Missing values and duplicates | None found | Nothing removed |
| Extra spaces in text | Trimmed in all text columns | Same name is never counted twice |
| Values out of range | None found | Nothing changed |
| Very high streams (IQR rule) | 21 songs | Kept, because they are hits and not mistakes |
| Repeated stream numbers | 24 songs have exactly 0.1, 1 or 10 million | Kept, then tested in question 9 |

Every other number in the streams column appears only once, so the 24 repeated ones may be rounded or default numbers. Without them, the Spearman correlation goes from 0.79 to 0.88, so the conclusion stays the same.

## 4. Results by genre

| Genre | Songs | Share of streams | Median streams per song (M) | Median popularity |
|---|---|---|---|---|
| Pop | 50 | 39.4% | 77.4 | 69 |
| Hip-Hop | 40 | 28.2% | 71.9 | 62.5 |
| Rock | 31 | 8.8% | 25.9 | 50 |
| Electronic | 20 | 6.9% | 14.9 | 47.5 |
| R&B | 26 | 6.5% | 44.2 | 49.5 |
| Latin | 9 | 5.6% | **107.7** | 68 |
| Country | 11 | 2.7% | 16.1 | 37 |
| Jazz | 5 | 1.3% | 24.9 | 43 |
| Indie | 5 | 0.4% | 16.8 | 38 |
| Classical | 3 | 0.1% | 14.7 | 37 |

Pop has the highest total, but it also has the most songs. Latin has the best median per song, but with only 9 songs it is a good sign and not a proof.

## 5. Results by song and artist

- *Into the Horizon* is the most popular song (95), and *Dreaming in the Mountain* is the most listened (1,842M streams).
- Only 4 songs are in both top 10 lists, so popular and most listened are not the same thing.
- Sofia Vega has 14.3% of all streams with only 6 songs. The top 10 artists together have 56.5%.
- By average popularity (artists with 3 songs or more), Sofia Vega is first (70.5) and Isaiah Thompson is second (69.8). 7 artists are in the top 10 for both streams and popularity.
- All 10 of the most listened artists are above the average popularity (53.9), and each has at least one song with a score of 82 or more.
- Emerald Coast has the most songs (10) but is number 11 in streams. More songs help (Spearman 0.55), but they are not enough.
- More songs don't make an artist more popular: the correlation with average popularity is -0.04.

## 6. Does the sound matter?

| Feature | Correlation with popularity | Correlation with streams |
|---|---|---|
| Danceability | 0.23 | 0.15 |
| Energy | 0.16 | 0.04 |
| Duration | 0.04 | 0.10 |
| Loudness | 0.02 | 0.07 |
| Tempo | -0.07 | -0.14 |

Not much. All of these numbers are weak, so the sound features alone don't explain why a song succeeds.

## 7. Advice for the business

1. **Keep the focus on Pop and Hip-Hop.** They bring about two thirds of the streams.
2. **Give Latin a chance, but start small.** The numbers per song are very good, but there are only 9 songs.
3. **Don't depend on one artist.** Support the other top artists too.
4. **Care about good songs more than many songs.**
5. **Don't pick a song only because of its tempo, loudness or length.**
6. **Look at streams and popularity together** when measuring success.

## 8. Limitations

- **Small data.** 200 songs, and some genres have only 3 to 5.
- **No release date.** Some songs may have more streams just because they are older.
- **Repeated stream numbers.** I couldn't confirm if the 24 values are real.
- **Correlation is not causation.** Two things can be related without one causing the other.

## 9. Next steps

- Check the repeated stream numbers with the source of the data.
- Add the release date and compare songs of the same age.
- Collect more Latin, Jazz, Indie and Classical songs, then compare the genres again.

## Repository contents

```
├── spotify_analysis.Zaid_Salem.ipynb   # full analysis with charts
├── requirements.txt
└── README.md
```

The dataset is not included because it is a course file.

## How to run

```bash
pip install -r requirements.txt
# place spotify.csv in the same folder as the notebook
jupyter notebook spotify_analysis.Zaid_Salem.ipynb
```

The charts and results are already saved in the notebook, so you can read it on GitHub without running it.

## Author

Zaid Salem Alkharabsheh · December 2026
