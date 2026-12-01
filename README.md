# DER1VA by VRCVS

**A polymetric 4-track sequencer for [Plinky 12](https://plinky12.com)** (designed for the Chords faceplate, also works with Blocks), freely inspired by **Kria**, the sequencer by [monome](https://monome.org) for ansible and grid.

Every track has its own rhythm, and every parameter (rhythm, notes, octaves, lengths, repeats) has its own loop and speed: the tracks drift against each other and the music never repeats the same way. Each track plays single notes, ready-made chords or free chords; a chord progression can steer them, a gentle drift keeps melodies alive, chance adds variation, and a keyboard in scale lets you play on top.

## Features

- **4 tracks**, each in one of three modes: **MONO** (one note), **CHRD** (ready-made chords from key and scale: triads, 7ths, sus4, 5ths, four voicings), **POLY** (several pads per column)
- **Kria-style pages**: rhythm, **NOTE**, **OCT**, **LEN**, **REP** (ratchets). Every page has its own **LOOP** (tap = 1 to there, press two steps = from one to the other) and **SPD**; hits have a **PROB** (100, 75, 50, 25 %)
- **Harmony (HARM)**: key, 12 scales and a progression of up to 8 chords (1, 2, 4 or 8 bars each). Tracks set to **FOL** follow the chords, the others play freely in scale
- **Drift (DRFT)**: per track, the melody slowly wanders in scale every time its loop comes round
- **Chance**: per-step live variation of notes, octaves, lengths and repeats (±1, ±2, ±3, always in scale and in harmony), plus **generate**: a whole new sequence for a track, or new values for one page
- **6 patterns**, each a full scene (rhythm, notes, track settings and its own progression), with copy, clear to a blank pattern and chain
- **Live**: mutes, **FILL**, **SKIP**, and a 3-row keyboard always in key and scale
- **Sound area** behind PRE: **PRE** (Plinky's sound picker, including your own presets and multisample banks from the SD card), **MIX** (volume, pan, delay and reverb send for the 4 tracks) and **SND** (the full Plinky sound editor: envelope, filters, chorus, sub, fold, sample, delay, reverb, EQ, XY pad). Shortcuts: hold PRE + T1–T4 = mixer, hold PRE + NOTE = sound editor
- **Blocks faceplate**: set FACE = BLOCKS on the panel settings page (right side button up) and row 1 pads 13–15 become MIX, SND and GEN
- **MIDI out** per track, **song save/load** with everything above

## Install

1. Open the [Plinky 12 Code Editor](https://plinky12.com/ide.html) in Chrome.
2. Start a blank panel and paste the contents of [`src/der1va.cpp`](src/der1va.cpp).
3. Select **Chords** as the faceplate and press **Test** to try it in the emulator.
4. Connect your Plinky 12 via USB and press **Flash**. Panels open in other IDE tabs are flashed together.
5. Power on holding the bottom-row pad shown for DER1VA in the IDE diagram.

## Manual

Recipe-style manuals with a map of the panel for every function:

- English: [`docs/DER1VA_manual_EN.pdf`](docs/DER1VA_manual_EN.pdf)
- Italiano: [`docs/DER1VA_manuale_IT.pdf`](docs/DER1VA_manuale_IT.pdf)

Start with "Try it in two minutes" on the first page: the demo song plays chords, a free melody and a bass in A minor.

## Notes

- Plinky plays up to **8 notes at once** in custom panels. When voices run out, chords give way first; bass and melody in MONO are never the first to be cut.
- The Plinky keeps the samples of all loaded sounds in 14 MB of flash. To use **4 of your own banks at once** (one per track), build them in the [Bank Builder](https://vrcvs.github.io/plinky12_bank_builder/) with **Banks loaded together: 4**. The same bank on several tracks counts once.
- Beta: tested in the Plinky 12 emulator and with a local test harness. Use at your own risk: the original firmware can always be restored from the Plinky 12 firmware page.

## Credits

- Freely inspired by **Kria** by monome (ansible and grid). No Kria code is used: DER1VA is a new implementation for Plinky 12.
- **Plinky 12** by mmalex and Making Sound Machines.
- DER1VA by **VRCVS** (Filippo Rieder) – Instagram [@vrcvs](https://www.instagram.com/vrcvs). Written with the help of Claude (Anthropic).

## License

[MIT](LICENSE)

---

### In italiano

DER1VA è un sequencer polimetrico a 4 tracce per Plinky 12, liberamente ispirato a Kria di monome. Ogni parametro (ritmo, note, ottave, durate, ripetizioni) ha un loop e una velocità propri, così le tracce si sfasano e la musica non si ripete mai uguale. Ogni traccia suona note singole, accordi pronti o accordi liberi; una progressione di accordi può guidarle, la deriva tiene vive le melodie, il caso aggiunge variazioni e una tastiera in scala ti fa suonare sopra. Installazione: incolla `src/der1va.cpp` nel Code Editor di plinky12.com, prova con **Test**, poi **Flash**. Manuale completo in [`docs/DER1VA_manuale_IT.pdf`](docs/DER1VA_manuale_IT.pdf).
