---
name: twang-compose-en
description: Write `.twang` song files for the Twang app (guitar backing + melody solo + lyrics): transcribe sheet music or tabs, build a song from an existing chord sheet, or compose a new song on request. Use when the user sends sheet music, a tab or a photo of a score, asks to "write a twang file", "convert this song for Twang", "compose a song…", or needs a .twang file fixed.
---

# Writing `.twang` files for the Twang app

A `.twang` file is a song the user opens in the Twang app (**Songs → New song → Paste a song** or **Open file**).
Twang backs each section with a strumming pattern, plays the written solo notes, and shows a scrolling tab, a fretboard and
lyrics so the learner can play along. **Twang is a guitar learning app**: every song must be playable on a real guitar and easy to read.

## 0. Look up the syntax and the strum list

Read `reference.md` (same folder as this file). It is generated from the app itself and contains the syntax, the
**strum list** (name, id, meter, BPM) and the **built-in phrases** (id, chord of each bar).
Never guess strum names or phrase ids: use only names/ids listed in `reference.md`. A wrong name makes the app pick the
closest strum and report an issue.

## 1. Identify the request

| Type | Input | Main work |
|---|---|---|
| Sheet | photo/PDF of a score, a tab | read key, accidentals, time signature, every note and duration, chord symbols; convert to string/fret |
| Existing song | title, chord page, lyrics | build the backing from chords + strum; **melody only with a source** (sheet/tab), never invent someone else's melody |
| Compose | genre, mood, key, tempo, length, lyric theme | write the progression, strums, melody solo, intro, ending, lyrics (if wanted) |

Ask only for what you cannot decide yourself (e.g. an existing song needs a melody but there is no source). The strum of
an existing song: check the chord page; if unknown, say clearly that it is a guess.

## 2. Song layout

- Header: `{twang: 1}` `{title}` `{artist}` `{source}` `{key}` `{tempo}`; one player doing backing and melody: `{one guitar: yes}`.
- Each section: `{section: <name> | name: <display name> | pattern: <strum> | bass: off|end|all}`.
  Name "Intro" = intro, "End" = ending, body sections are A, B, C…; variations A′, A″.
- Identical repeats: `{form: Intro, A x2, B, A, End}`; slightly different (e.g. last bar) → a separate A′.
- `[chord]` opens **one bar**; `[Am*2]` holds 2 bars; `[Am E7]` two chords in one bar (half each); `[-]` a silent bar.
- Lyrics: each **lyric line is one phrase** (the app shows karaoke by phrase). Pickup words before the first chord of a line belong to the end of the previous bar.
- Meters in the app: 4/4, 3/4, 2/4, 6/8, 12/8. Others: merge bars (3/8 → two bars as one 6/8 bar; 2/2 → 4/4).

## 3. Solo notes `{lead: step:string:fret[h|p|s] …}`

Write right after the bar's `[chord]`; steps count from the start of that bar and **may run into the next bars**.

| Meter | Steps/bar | Beats at step | 1 step = |
|---|---|---|---|
| 4/4 | 16 | 0, 4, 8, 12 | sixteenth |
| 3/4 | 12 | 0, 4, 8 | sixteenth |
| 2/4 | 8 | 0, 4 | sixteenth |
| 6/8 | 12 | 0, 6 | sixteenth (eighth = 2) |
| 12/8 | 12 | 0, 3, 6, 9 | triplet eighth |

Durations in 4/4: whole 16, half 8, quarter 4, eighth 2, sixteenth 1, dotted quarter 6, dotted eighth 3.
A note rings until the next note **on the same string**; high strings (1-2-3) are cut when another note follows, **bass strings
6-5-4 ring** until replayed. `h` hammer-on, `p` pull-off (same string as the previous note), `s` slide. Same step on several
strings = double stop/chord; **one note per string per step**. Frets 0–15.

The backing keeps playing, quieter under the solo. `{one guitar: yes}`: the backing uses shapes the hand can hold together
with the melody and leaves the melody strings free; bars that use all 6 strings mute the backing. Built-in phrases `{insert: id}` can be combined.

### Pitch → string/fret (standard tuning)

Open strings (MIDI): 6 = E2 (40), 5 = A2 (45), 4 = D3 (50), 3 = G3 (55), 2 = B3 (59), 1 = E4 (64). Fret = MIDI − open string.
- **Guitar sounds an octave below written pitch**: transcribing a melody from piano/treble clef, read it like guitar music
  (written E5 = open string 1). Bass clef: keep real pitch if ≥ E2, otherwise raise an octave.
- Open position (frets 0–4) first; higher melodies go to 5th position (frets 5–8) or 7th.
- Keep a phrase in one position (no jumps over 4–5 frets); consecutive notes prefer adjacent strings.

Open position (real pitch): string 1: E F F♯ G G♯ (0–4) · string 2: B C C♯ D D♯ · string 3: G G♯ A A♯ B ·
string 4: D D♯ E F F♯ · string 5: A A♯ B C C♯ · string 6: E F F♯ G G♯.

## 4. Composing: practical rules

- **Styles** (pick strums from `reference.md`):
  - Vietnamese bolero: minor keys (Am, Em, Dm), 60–75 BPM, strummed bolero for verses, arpeggiated bolero for intros; Am–Dm–E7–Am with an E7→Am bass run.
  - Ballad/Pop: major keys (C, G), 70–90 BPM; C–G–Am–F, C–Am–F–G.
  - Slow rock: 12/8, 54–66 BPM; C–Am–F–G or Am–Em–F–E7.
  - Waltz/Boston: 3/4; Rumba/Bossa: 4/4.
- Typical form: Intro 2–4 bars → A (8 bars) → B/chorus (8 bars) → A → End 2 bars.
- Melody: strong beats on chord tones (root, third, fifth); passing notes on weak beats; 2- or 4-bar phrases, question and
  answer; end phrases on the tonic. In minor keys use harmonic minor (G♯ before A) at E7→Am.
- Original lyrics: rhyme, fit the syllables to the meter (4/4 about 6–8 syllables per bar).

## 5. Self-check before delivering

- Every strum name and phrase id exists in `reference.md`; chords are types the app supports (no slash chords like C/G).
- Notes: one note per string per step; frets ≤ 15; phrases in one position; strong beats on chord tones.
- Each bar's durations fit the meter (last step of a bar < steps per bar, unless deliberately running over).
- Phrases: the chords of the bars a phrase covers match the phrase's chords.
- Each bar's chord matches the source (sheet/chord page).

The user does the final check in the app: **Songs → New song → Paste a song** (paste the text) or **Open file**.
The preview lists every issue with its line number; fix that line and paste again. If you cannot listen to the result,
say the song has not been checked by ear and ask the user to play it in the app and give feedback.

## 6. Delivering

- Deliver the text in one code block (the user copies it and uses Paste a song), or a `.twang` file if your tools can create files.
- Fill `{source}` honestly: "Original", "Transcribed from …", "Chords from …".
- **Copyright**: songs still under copyright are for the user's own practice only. Do not encourage publishing their lyrics
  or transcribed melodies; to share, share only the backing (chords, strums, sections), public-domain songs or original songs.
- Missing features (meters the app lacks, techniques it cannot notate): approximate and say exactly what was changed.

## Examples

Folder `examples/` in this skill: `mua-pho-cu.twang` (bolero backing with built-in phrases, original song),
`fur-elise.twang` (piano sheet transcribed for guitar, arpeggiated bass, 3/8 → 6/8, `{one guitar: yes}`, public domain).
Directive and section keywords also accept the Vietnamese forms used in these examples.
