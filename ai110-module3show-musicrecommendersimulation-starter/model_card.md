# 🎧 Model Card: Music Recommender Simulation

## 1. Model Name

VibeFinder 1.0

---

## 2. Intended Use

Generates a ranked list of songs from a small catalog based on a user's favorite genre, mood, and target energy. Built for classroom exploration of recommender systems, not for real users.

---

## 3. How the Model Works

Each song is compared to the user's preferences. A matching genre adds 2 points, a matching mood adds 1 point, and energy adds up to 1 point based on how close the song's energy is to the user's target. Songs are ranked by total score, highest first.

---

## 4. Data

The catalog has 10 songs covering genres like pop, lofi, rock, ambient, jazz, synthwave, and indie pop, with mood, energy, tempo, valence, danceability, and acousticness features. It is too small to represent most real musical taste.

---

## 5. Strengths

It gives sensible results for clear-cut profiles like "pop, happy, high energy," correctly surfacing matching songs first with clear reasons.

---

## 6. Limitations and Bias

The system overweights genre, so it can keep recommending the same genre even when mood or energy would be a better fit. With 10 songs and pop appearing most often, pop-leaning profiles get more variety than niche-genre profiles, which is an example of a filter bubble.

---

## 7. Evaluation

Tested with pop/happy, lofi/chill, and rock/intense profiles. Each returned genre-matching songs first, as expected. Halving the genre weight showed mood and energy matches rising in rank, confirming the scoring is weight-sensitive.

---

## 8. Future Work

- Add collaborative filtering signals alongside content-based scoring
- Introduce a diversity penalty so the same genre doesn't dominate every list
- Let users weight features themselves (e.g., prioritize energy over genre)

---

## 9. Personal Reflection

Implementing the scoring rule made it clear how much a recommender's behavior depends on its weights, not just its data — small weight changes can noticeably shift the results.
