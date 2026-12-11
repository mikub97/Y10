# Maths Trail

Single-file maths check-up for the Cambridge Lower Secondary Checkpoint (Stage 9)
and the Y10 entry test. Static HTML/CSS/JS, no backend, no dependencies except
Google Fonts.

Currently: a 28-question diagnostic (Part 1: one warm-up question per topic,
Part 2: one Y10-level question per topic), two bonus puzzles, and a
topic-by-topic summary with tutor notes (wrong answers + the likely
misconception behind each one, copyable as text).

## Run locally

Open `index.html` in a browser — no server needed.

## Publish on GitHub Pages

```bash
cd maths-trail
# first create an empty public repo named Y10 on github.com (no README)
git init
git add index.html README.md
git commit -m "Y10 maths check-up"
git branch -M main
git remote add origin git@github.com:mikub97/Y10.git
git push -u origin main
```

Then in the repo: Settings → Pages → source `main`, folder `/ (root)`.
The page will be at `https://mikub97.github.io/Y10/`.

## Data

Nothing is sent anywhere. Answers are kept only in the browser's
`localStorage`, so a reload in the middle of the lesson doesn't lose progress.
