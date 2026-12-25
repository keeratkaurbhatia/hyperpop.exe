<div align="center">
  <img src="assets/radial_flip.png" width="380" alt="Radial Spectrogram of Hyperpop Flip" />

  <h1>hyperpop.exe</h1>
  <p><em>pure python DSP that turns opera into hyperpop, written on fumes.</em></p>
</div>

---

## why this exists
Main project failed its run after 5–6 hours, sleep was already gone, and a Y2K PinkPantheress playlist was stuck looping in Opera. So I built this instead of going to bed.

No gen AI, no prompt-a-song black boxes—just `librosa`, `numpy`, and late-night DSP.

## the notebook situation
The `.ipynb` is committed in the repo. GitHub just refuses to render it because it's too big. Rather than making you download it, the charts below show what the script actually did to the audio.

## demo
https://github.com/user-attachments/assets/2f814ab0-36d3-4d11-a56b-a77a1774211c

*(raw lossless file: [`demo/vesti-la-giubba-hyperpop.wav`](demo/vesti-la-giubba-hyperpop.wav) — yes, this is Enrico Caruso crying over his unfaithful wife, now with stutter glitches and a 140 Hz shelf.)*

## the pipeline

```mermaid
flowchart LR
    A[input_song] --> B[BPM & Key Analysis]
    B --> C[Pitch / Tempo Shift]
    C --> D[Hyperpop FX & Glitching]
    D --> E[Compression / Limiting]
    E --> F[demo/vesti-la-giubba-hyperpop.wav]
```

## the graphs (how and why the audio changed)

### 1. radial spectrogram (`radial_flip.png`)
A polar STFT of `demo/vesti-la-giubba-hyperpop.wav` where time wraps around the circle and frequencies radiate outward.
* **Why the dark blue wedges are there:** The script slices and mutes tiny chunks of the audio for stutter/glitch transitions. Leaving dead gaps forces the ear to reset right before the next beat drops.
* **How the outer waves formed:** Time-stretching and pitch-shifting smear the original vocal vibrato, warping those harmonics into tight, wobbling ripples on the outside while the low-end stays anchored in that dense gold inner ring.

### 2. waveform comparison (`waveform_diff.png`)
![Waveform Comparison](assets/waveform_diff.png)

A 15-second slice, original (cyan) vs. flip (magenta).
* **How it got so thick:** Opera relies on quiet breaks (like 0–3s and 9–12s) and peaks around ±0.5. To get the hyperpop wall-of-sound, the signal gets run through heavy compression and limiting—which drags the quiet tails up and clamps the loudest peaks down.
* **Why I did it:** Constant forward pressure. Everything hovers near ±0.8 so the track never loses momentum or dips in perceived loudness.

### 3. frequency response (`eq_profile.png`)
![Average Frequency Response](assets/eq_profile.png)

30-second average magnitude, original (cyan) vs. flip (magenta).
* **Why there's a giant shelf at 120–170 Hz:** Classical recordings roll off low-end weight so the vocal sits alone (the original drops near -50 dB at 120 Hz). Boosting the flip up to roughly -8 dB around 140–160 Hz creates room for a heavy kick/bass foundation that wasn't there before.
* **How the 5 kHz+ top end stayed bright:** Acoustic voices naturally fade toward -60 dB at the top. Pitch-shifting upward, distortion harmonics, and glitch cuts all generate new high-frequency overtones, keeping everything past `10⁴ Hz` loud and crispy.

## usage
```bash
python hyperpop.py
```
1. Drop your track in as `input_song`.
2. Run the script.
3. Listen to [`demo/vesti-la-giubba-hyperpop.wav`](demo/vesti-la-giubba-hyperpop.wav).

## credits & license
The source recording used for the demo is in the **Public Domain** (free of known copyright restrictions):

* **Track:** *Vesti la giubba* (from *Pagliacci* by Ruggero Leoncavallo)
* **Performer:** Enrico Caruso (recorded March 17, 1907)
* **Source:** [`Vesti_La_Giubba.ogg`](https://commons.wikimedia.org/wiki/File:Vesti_La_Giubba.ogg) via Wikimedia Commons (originally from [Internet Archive](https://archive.org/download/Caruso_part1/Caruso-IPagliacci-VestiLaGiubbaMarch171907a.mp3))
* **License:** Public Domain (`PD-old` / `CC-PD-Mark`) — modified via pitch shifting, time stretching, glitch gating, EQ, and compression.

---
*built with `librosa`, `numpy`, `matplotlib`, a Y2K PinkPantheress playlist in Opera, and zero energy left.*
