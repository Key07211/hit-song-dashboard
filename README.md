# Hit-Song Promotion Dashboard

IEOR 242A final project, Section 5: an interactive dashboard for the hit-song
prediction study (Billboard Hot 100 hits vs non-hits, 1960–2019, Spotify audio
features).

- **Design a Hit** – mix a track on a DJ-style console and watch XGBoost, random
  forest and logistic regression score it live; Q1 (how hit audio changed), Q2
  (which features separate hits) and Q3 (prediction) panels for the knob in focus.
- **Promote this track?** – the Part 6 decision policies (break-even threshold and
  budget with unequal costs) applied to the track, checked against held-out songs.

The page is one self-contained file (`index.html`): data, models and Plotly are
embedded, so it runs entirely in the browser. It is built from the team's notebooks
by `build_dashboard.py` in the project folder.

Probabilities come from a sample with equal numbers of hits and non-hits; they are a
historically informed hit-potential score, not a forecast of future success.
