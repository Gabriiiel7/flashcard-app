# 🎵 Music Recommender Simulation

## Project Summary

In this project you will build and explain a small music recommender system.

Your goal is to:

- Represent songs and a user "taste profile" as data
- Design a scoring rule that turns that data into recommendations
- Evaluate what your system gets right and wrong
- Reflect on how this mirrors real world AI recommenders

This version is a content-based recommender: it scores songs against a user's taste profile using genre, mood, and energy, and returns the top matches with a plain-language explanation.

---

## How The System Works

Each song uses genre, mood, energy, tempo_bpm, valence, danceability, and acousticness. The UserProfile stores a favorite genre, favorite mood, and target energy. The Recommender scores each song: +2.0 for a genre match, +1.0 for a mood match, and up to 1.0 point based on how close the song's energy is to the user's target energy. Songs are sorted by score and the top k are returned.

---

## Getting Started

### Setup

1. Create a virtual environment (optional but recommended):

   ```bash
   python -m venv .venv
   source .venv/bin/activate      # Mac or Linux
   .venv\Scripts\activate         # Windows

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Run the app:

```bash
python -m src.main
```

### Running Tests

Run the starter tests with:

```bash
pytest
```

You can add more tests in `tests/test_recommender.py`.

---

## Sample Recommendation Output

Paste a sample of your recommender's output here as a text block so a reader can see what it produces:

```
Top recommendations:

Sunrise City - Score: 3.98
Because: genre match (+2.0), mood match (+1.0), energy closeness (+0.98)

Gym Hero - Score: 2.87
Because: genre match (+2.0), energy closeness (+0.87)

Rooftop Lights - Score: 1.96
Because: mood match (+1.0), energy closeness (+0.96)

Night Drive Loop - Score: 0.95
Because: energy closeness (+0.95)

Storm Runner - Score: 0.89
Because: energy closeness (+0.89)
```

---

## Experiments You Tried

Halving the genre weight and doubling the energy weight made energy-matching songs rank higher even without a genre match, showing the recommendations are sensitive to weight tuning.

---

## Limitations and Risks

- It only works on a tiny catalog (10 songs)
- It does not understand lyrics or language
- It over favors genre matches since genre carries the highest weight

---

## Reflection

Read and complete `model_card.md`:

[**Model Card**](model_card.md)

Building this showed how a recommender turns raw song attributes into a ranked list using simple weighted rules. Bias can creep in easily: since genre is weighted highest and the catalog is small, the system tends to repeat the same genre for a given user instead of surfacing diverse options that might still match their mood or energy.



