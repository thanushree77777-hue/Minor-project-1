# Minor-project-1
# GroupDNA — WhatsApp Group Chat Analyzer

A Python tool that parses a WhatsApp chat export and generates a personality

and activity analytics report — built using only Python fundamentals and NumPy.

## What it does

Reads a raw WhatsApp `.txt` export and produces a report covering:

- Group overview & per-person message stats

- Busiest day/hour analysis

- NumPy-based activity heatmap (6x24 matrix: person x hour)

- Top group vocabulary (word frequency)

- Response speed leaderboard & longest silent streaks

- Personality archetype detection — 8 core archetypes + 2 custom ones

  (The Planner, The Meme Lord)

- Per-person stat cards summarizing each member's profile

## Constraints — what I allowed myself to use

**Allowed:** core Python (strings, lists, dicts, sets, tuples, loops, conditionals,

functions), NumPy (`np.zeros`, indexing, slicing, aggregations), `open()`/file I/O,

`datetime.strptime` and `timedelta` only.

**Forbidden (and avoided):** pandas, matplotlib/seaborn/plotly, `collections.Counter`/

`defaultdict`, regex (`re`), any AI/ML libraries.

## How to run it

1. Open the notebook in Google Colab

2. Upload `hostel_bois.txt` to the Colab session (or place it next to the notebook)

3. Runtime → Run all

This project was built with substantial assistance from Claude (Anthropic) —

used to write, explain, and debug code across all features. See the notebook's

reflection cell for details.
