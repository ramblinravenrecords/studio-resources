# DAW Routing Recipes (Ableton Live, Logic Pro, Reaper, FL Studio)

Practical studio routing setups for **[Figment](https://ramblinravenrecords.com/plugins/figment)**, **[Daze](https://ramblinravenrecords.com/plugins/daze)**, and **[OE-73 Opto Envelope](https://ramblinravenrecords.com/plugins/oe-73-opto-envelope)**.

---

## 1. Keying OE-73's Photocell From a Kick or Snare (J2 External Sidechain)

Drive a sustained guitar chord, Rhodes pad, or bass drone with your live drummer's pocket without drawing a single automation lane.

1. Insert **OE-73 Opto Envelope** on your synth pad, guitar, or bass track.
2. Open the main-board trim panel and switch **Key Input (J2)** to **External Sidechain**.
3. Route your drum bus (or Kick/Snare track) into OE-73's sidechain input:
   - **Ableton Live:** Expand OE-73's device header (`▼`) → **Sidechain** → select your Kick or Drum Bus (Pre-FX or Post-FX).
   - **Logic Pro:** Open OE-73 AU → top-right **Side Chain** menu → select your Kick/Snare audio track or bus.
   - **Reaper:** Drag the **Route** button from your Kick track directly onto the OE-73 plugin window (automatically routes channels `1/2 → 3/4`).
   - **FL Studio:** Sidechain the Kick mixer channel to the pad channel → open OE-73 Wrapper Settings (gear icon) → **Processing** → assign Sidechain input `1`.
4. Set **MODE** to `BAND` or `MIX`, **DRIVE** to `UP`, and dial **PEAK** until the photocell blooms right on every kick hit. Try **OE-73S Stereo = `SPLIT`** for wide counter-sweeping stereo motion.

---

## 2. Parallel Talking Bass Synth With Daze Split Output (Dry Left / Wet Right)

Keep sub-bass rock-solid down the center while sculpting Daze's vocal formant synth layer separately.

1. Insert **Daze** on a stereo bass track (or aux bus fed from your bass DI).
2. Set **Voicing** to **`Bass`** for tight low-E/B pitch tracking.
3. Switch Daze output mode to **`Split (Dry L / Wet R)`**.
4. Split the stereo output onto two mono channels (or use an Audio Effect Rack in Ableton / Channel Splitter in Reaper):
   - **Left (Dry DI):** Compress heavily, keep centered, preserve 40–120 Hz weight.
   - **Right (Wet Formant Synth):** High-pass around 140 Hz, add subtle stereo chorus or room reverb, and blend to taste.

---

## 3. Hands-Free Live Micro-Looping With Figment + MIDI Footswitch

1. Insert **Figment** on your guitar or synth track (or launch **Figment Standalone**).
2. Connect any USB MIDI footswitch sending momentary CC messages.
3. Map footswitch A to **Tap Tempo** and footswitch B to **Hold / Freeze** via your DAW's MIDI Learn (or Standalone MIDI settings).
4. Start in **`Wash`**, **`Layer`**, or **`Cascade`** mode with **`Duck`** enabled in the Colour strip so repeats tuck cleanly behind your playing and bloom during pauses.
