# Pure Data & PlugData Projects (`pure_data_projects`)

> `sudo learn && sudo build` — Open-source generative patches, rhythmic sequencers, synthesis studies, and drum samples by **Mohammad Shaique Ali** (`shaique2384`).

This folder lives inside `shaique2384/choturthi2384` (`shaique2384OpenSourced/pure_data_projects`) and brings together experimental **Pure Data (Pd)** and **PlugData** patches, accompanying reference PDFs/audio renders, and BandLab drum samples.

---

## What Is Pure Data & PlugData? (For Complete Beginners)

If you have never opened Pure Data or PlugData before, here is the quick version:

* **Pure Data (Pd):** A free, open-source visual programming language for sound, music, and multimedia. Instead of typing lines of traditional code, you connect boxes ("objects") with virtual patch cords to route audio, control data, and sequencing logic.
* **PlugData:** A modern, open-source environment and DAW plugin (VST3 / AU / CLAP / LV2) built around Pure Data that runs standalone or directly inside your DAW/plugin host. Because `.pd` files are plain text patch definitions, patches built in Pure Data or PlugData can be opened and explored in PlugData.

---

## Repository Contents (`pure_data_projects`)

### Patches & Documentation
* `drumSoloKaspi.pd` & `drumSoloKaspi.pdf` — Modular hybrid sequencer and generative drum/synth patch inspired by Roni Kaspi, paired with its architecture & research notes.
* `pantheon57.pd`, `pantheon57.pdf`, & `pantheon57.wav` — Composition and synthesis patch inspired by the *Pantheon* intro, exploring multi-cycle structure and real-time DSP routing, alongside a reference PDF and audio render.
* `melody.pd` — Melodic patch module/study.
* `paperCaeneus.pd` — Experimental Pure Data / PlugData patch.

### Drum & Percussion Samples (`.wav`)
Keep these `.wav` files in the same folder structure as the patches so sample-loading objects can locate them cleanly:
* **Closed Hi-Hats:** `CL_01_hi-hats_BANDLAB.wav` through `CL_05_hi-hats_BANDLAB.wav`
* **Open Hi-Hats:** `O_01_hi-hats_BANDLAB.wav` through `O_05_hi-hats_BANDLAB.wav`
* **Kicks:** `kick_01_BANDLAB.wav` through `kick_05_BANDLAB.wav`
* **Snares:** `snare_01_BANDLAB.wav` through `snare_05_BANDLAB.wav`
* **Toms:** `toms_01_BANDLAB.wav` through `toms_05_BANDLAB.wav`

---

## How to Download & Load Into PlugData (Step-by-Step)

### Step 1: Download the Files
1. Go to the `pure_data_projects` folder on GitHub (`shaique2384/choturthi2384` on the `main` branch).
2. Download the entire repository or folder so **all `.pd` files and `.wav` files stay together** in the same directory structure (don't move a `.pd` file out on its own if it references nearby sample files).
3. If you downloaded a `.zip` archive, extract/unzip it to a normal folder on your computer (for example, `Documents/pure_data_projects`).

### Step 2: Install PlugData
1. Download and install **PlugData** from the official PlugData website/releases for your operating system (Windows, macOS, or Linux).
2. You can run PlugData as a **standalone app** or load the **PlugData plugin** inside a DAW/host.

### Step 3: Open a Patch in PlugData
1. Launch **PlugData**.
2. Go to **File → Open...** (or drag and drop `drumSoloKaspi.pd`, `pantheon57.pd`, `melody.pd`, or `paperCaeneus.pd` directly into the PlugData window).
3. Check that **Audio / DSP** is turned **ON** (look for the audio/DSP toggle or audio settings in PlugData and verify your audio output device and sample rate are active).
4. **Turn your volume down first** when testing generative or feedback-capable patches, and use headphones or studio monitors rather than cranked speakers right away.
5. Look for start/play toggles, bang buttons, or sliders on the patch canvas to trigger playback and explore how signals flow from top to bottom.

### Quick Troubleshooting for First-Timers
* **No sound?** Confirm DSP/audio processing is enabled in PlugData and that the right audio output device is selected in PlugData's audio settings.
* **Missing samples error?** Make sure you extracted the `.zip` file completely and kept the `.wav` files in their folder rather than running directly from inside a compressed archive.
* **Want to inspect how it works?** Switch between **Run / Play mode** and **Edit mode** in PlugData to click toggles or inspect object connections without accidentally dragging wires during playback.

---

## License

Licensed under the **GNU General Public License v3.0 (GPL-3.0)**. You are free to run, study, modify, and distribute the code and patches, provided that any derivative or combined works you distribute are also licensed under GPL-3.0 with full source code made available. See the `LICENSE` file in the repository for full terms.
