[README (2).md](https://github.com/user-atfiles/37006976/README.2.md)tachments/
# 🔮 Hunch

An Akinator-style guessing game for *Percy Jackson & the Olympians*. Think of a character, answer a few questions, and Hunch works out who it is. If it gets it wrong, you can tell it the answer and it learns.

It has no machine learning libraries and no external API. The guessing is Bayesian probability written in plain Python, with a small Flask front end.

## Features

- 24 characters and 26 questions out of the box
- Five answers: Yes, No, Probably, Probably not, Don't know
- Picks the most informative question each turn, not a fixed list
- Tolerates mistakes: one wrong answer lowers a character's score but never rules them out
- Learns from every finished game, including characters it has never seen
- Playable in the browser or in the terminal

## Quick start

You need Python 3.9 or newer.

```bash
git clone https://github.com/hims-m/Hunch.git
cd Hunch
python -m venv venv
```

Activate the virtual environment:

```bash
venv\Scripts\activate         # Windows
source venv/bin/activate      # macOS / Linux
```

Install Flask and start the game:

```bash
pip install flask
python app.py
```

Open http://127.0.0.1:5000 and press **Start**.

### Play in the terminal

```bash
python play_cli.py
```

This version doesn't need Flask. Answer with:

| Key | Meaning |
|---|---|
| `y` | Yes |
| `n` | No |
| `p` | Probably |
| `pn` | Probably not |
| `d` | Don't know |

## How it works

**1. Every character has a probability for each question.** `data.json` stores the chance that the answer is "yes". For example, "Is your character a demigod?" is 0.95 for Percy and 0.05 for Zeus. Unknown traits count as 0.5.

**2. Each answer updates the scores with Bayes' rule.** All characters start equally likely. After each answer:

```
new score ∝ old score × P(this answer | character)
```

Answers are turned into a value `v`: Yes = 1, Probably = 0.75, Probably not = 0.25, No = 0. The likelihood is `v × p + (1 − v) × (1 − p)`, where `p` is the character's stored probability. "Don't know" changes nothing. Probabilities are kept between 0.05 and 0.95, which is why a single wrong answer can't eliminate the right character.

**3. The next question is the one expected to teach it the most.** For each unasked question, Hunch calculates the average entropy (uncertainty) that would remain after a yes or a no, then asks the question with the lowest result.

**4. It guesses when it is confident enough.** That means the top character reaches 80%, 20 questions have been asked, or there are no questions left.

**5. It learns from the result.** If the character is already known, each stored probability moves 10% of the way towards your answer. If the character is new, it is saved with the answers you gave.

## Project structure

| Path | Purpose |
|---|---|
| `engine.py` | The game logic: scoring, question choice, guessing, learning |
| `app.py` | Flask routes; keeps the current game in the session cookie |
| `play_cli.py` | Terminal version |
| `build_pjo.py` | Source list of questions and characters; generates `data.json` |
| `data.json` | The live knowledge base, updated after each game |
| `templates/`, `static/` | The web page and its styling |

## Configuration

| Setting | Where | Default |
|---|---|---|
| `SECRET_KEY` | Environment variable | `dev-only-key` (local use only) |
| `GUESS_THRESHOLD` | `engine.py` | `0.8` |
| `MAX_QUESTIONS` | `engine.py` | `20` |
| `LEARNING_RATE` | `engine.py` | `0.1` |
| `MIN_P`, `MAX_P` | `engine.py` | `0.05`, `0.95` |

`python app.py` runs Flask in debug mode, so use it on your own machine only. To host the game, set a real `SECRET_KEY` and run it with a production WSGI server.

## Adding characters and questions

Edit `build_pjo.py`. List a character's "yes" traits, then any in-between ones. Everything else is treated as "no":

```python
"Tyson": ("male creature sea crafting one_eye", {"camp": 0.4, "fighter": 0.5}),
```

Then rebuild:

```bash
python build_pjo.py
```

> **Warning:** this overwrites `data.json`, including everything learned from games and any characters taught by players. Back the file up first.

To use a different theme, replace `QUESTIONS` and `CHARACTERS` with your own and change the intro line in `templates/index.html`.

---

An unofficial fan project, not affiliated with Rick Riordan or his publishers.
