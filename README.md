# SpeakKit — Find Your Voice, Own the Room

A public-speaking rehearsal studio in a single HTML file. Most people are not
bad speakers — they are under-rehearsed. SpeakKit gives you a stage, a timer,
a filler-word counter and a new topic every day, so the next time it matters,
you have already done it.

**Live:** https://abhiramunni.github.io/speakkit/

## What it does

- **The stage** — a speech timer (count up or count down) with 1/2/3/5/10-minute
  targets, a progress bar, and a live pace line that tells you which word of
  your text you should be near at a natural 130 words a minute. Session stats
  (sessions, total speaking time, fillers counted) update as you practise.
- **Filler-word counter** — tap Um, Uh, Like, You know, So or Basically every
  time you catch one. Shows this session's total, fillers per minute, and your
  best session rate. Log a run to save it.
- **Impromptu topics** — 36 topics in 6 categories (Personal, Opinion, Story,
  Work, Fun, Local flavour). Deal one, take a 30-second prep clock, then speak
  for one minute on the timer.
- **Your speeches** — a library for the talks you are working on. Each card
  shows word count, running time at 130 wpm, target time and practice count.
  Open one for the full text and a practice log; practise it straight from the
  card. Starts with one sample speech, "My First Talk" (131 words, about
  1 minute).
- **Pace checker** — paste any text and see how long it takes to say at 130
  (conversational), 150 (brisk) and 180 (fast) words a minute.
- **The 7-day challenge** — one tiny speaking task a day, from talking about
  your day out loud to delivering a saved speech standing up. Streak ring
  fills as you tick days off.
- **Rate yourself** — after a run, score Clarity, Pace, Eye contact and
  Structure out of 5. Latest scores and a 5-entry history are saved.
- **Speaking myths quiz** — 6 true/false questions with explanations; best
  score saved.
- **Plain-words guides** — 6 short guides: talk structure, strong openings,
  voice (pace/pause/volume), body language, handling nerves, answering
  questions.
- **Your data** — copy a speaking summary, remove the sample speech, or erase
  everything. No signup, no uploads; everything lives in localStorage.

## Design

Warm editorial palette (ivory paper, espresso ink, bronze/amber/terracotta),
Fraunces + Inter, a cinematic spotlight intro with tap-to-skip (quick version
on return visits), a 3-step onboarding tour, Ken Burns drift on the two
AI-generated warm-editorial photos, and a "rehearsal stage" layout: hero photo
band, dark stage console, topic deck, speech library, pace panel, challenge
track, self-score and quiz.

## Numbers, checked by hand

- Sample speech: 131 words → about 1 min 0 sec at 130 wpm.
- Pace checker: 260 words → 02:00 at 130 wpm, 01:44 at 150 wpm, 01:27 at 180 wpm.
- 36 topics (6 categories × 6), 7 challenge days, 6 quiz questions
  (answers: False, False, True, False, False, True), 6 guides, 6 filler words.

## QA

`qa-test.js` — 70 headless jsdom assertions, all passing, zero uncaught JS
errors (`node qa-test.js`). Covers the timer (start/pause/reset, count-up and
count-down, presets), filler counting and session logging, word counts, topic
dealing and the prep clock, the speech library and drawer, the pace checker
maths, the challenge streak, self-score saving, the quiz, persistence in
localStorage, and a check for stray emoji or "undefined" in visible text.

## Files

- `index.html` — the app (photos referenced as `speakkit-hero.webp` /
  `speakkit-flatlay.webp`)
- `speakkit-hero.webp`, `speakkit-flatlay.webp` — AI-generated photos
- `qa-test.js` — the QA suite
- `favicon.svg` — microphone mark
- `LICENSE` — MIT
- `.nojekyll` — GitHub Pages serves the files as plain static files

## Licence

MIT.
Verified live 2 Dec 2026: intro, stage timer, topics, library, pace checker, challenge, quiz and guides all render.
