# Changelog

## 0.6 (beta) – December 2026
- Blocks faceplate: a panel settings page (right side button up) with FACE = CHORDS / BLOCKS, saved on the Plinky. With BLOCKS, row 1 pads 13–15 become MIX, SND and GEN (a new sequence for the selected track)
- Manuals: a "Blocks faceplate" section in chapter 4

## 0.5.3 (beta) – November 2026
Fixes from the community-panels review (thanks mmalex!):
- Changing a track's MODE to MONO or CHRD now reduces chords to single notes only in the current pattern; the other patterns keep theirs
- Copying a pattern now copies its harmony progression too, as the manual says
- Keyboard notes held while scrolling into the system settings are released
- Manual: new recipe 14, "Polyrhythm: a 12-step melody against 16", and a note in recipe 3 that the rhythm loop shortens only the rhythm

## 0.5.2 (beta) – November 2026
First public release.

- **Sound area** behind PRE, with three tabs: PRE (sound picker), MIX (volume, pan, delay and reverb send for the 4 tracks, with mutes) and SND (Plinky's full sound editor and the delay, reverb and EQ of the song, with the XY pad). Shortcuts: hold PRE + T1–T4 opens the mixer, hold PRE + NOTE opens the sound editor. The main screen and its keyboard are unchanged
- **Chance**: hold PROB on NOTE, OCT, LEN or REP and tap a step for a live variation of ±1, ±2 or ±3 (notes move in scale degrees, so they stay in scale and in harmony). Hold PROB + T1–T4 to generate a whole new sequence for a track, PROB + a page button to generate new values for that page only
- **Patterns are scenes**: track settings (MODE, TYPE, VOIC, FOL, GLD, REG, DRFT) and the harmony progression now belong to each pattern. Copying a pattern copies them too. Songs saved by earlier versions load with their settings copied to every pattern
- **Clear a pattern**: hold it for 2 seconds and let go when it blinks red. Only that pattern goes back to the defaults (MONO, one note per step, no repeats, 100 % chance, the I chord only)
- **Stronger contrast** between lit, dim and off pads
- Renamed from 0NDA to DER1VA

## 0.3 (beta) – November 2026
- Control names in English; manuals in Italian and English with a map for every recipe and the printed faceplate labels
- LOOP: one tap = from step 1 to there, two pads pressed together = from one to the other
- Demo song: chords on T1, a free melody on T4, a bass on T3, all loops 16 steps

## 0.2 (beta) – November 2026
- Hold-and-tap gestures work reliably on the hardware (modifiers no longer rejected as crowded touches)
- Hits outside the loop are shown dimmed; the loop lights up while LOOP is held
- The chain starts from its first pattern

## 0.1 (beta) – November 2026
- First version: 4 tracks with Kria-style pages and per-parameter loops and speeds, MONO / CHRD / POLY modes, harmony with key, 12 scales and progression, drift, 6 patterns with chain, FILL, SKIP, mutes, keyboard in scale, MIDI out, sounds from the system picker, song save/load
