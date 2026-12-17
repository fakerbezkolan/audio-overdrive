# OVERDRIVE (+120 dB)

An extreme, 100% client-side audio gain booster and distortion tool running directly in the browser via the **Web Audio API**. Zero server uploads — all audio decoding, clipping, and encoding happen locally on your device.

## Features
- **Extreme Gain (+0 to +120 dB):** Boost audio up to `1,000,000x` linear amplitude with quick presets (`+20 dB`, `+50 dB`, `+100 dB`, `+120 dB`).
- **Hard & Soft Clipping:** Switch between brutal brickwall clamping (`[-1, 1]`) and smooth `tanh` saturation.
- **Pre-Clip Bass Boost:** Optional `+12 dB` low-shelf EQ at `120 Hz` applied before distortion.
- **Dual Waveform Visualizer:** Real-time canvas comparison of the original (blue) vs. overdriven (orange) waveform with live clipping telemetry.
- **Safe A/B Preview Player:** Seamlessly toggle between Original and Overdriven audio with output volume safely defaulted to `10%`.
- **Offline Export:** Download as lossless 16-bit `.WAV` (pure JS) or `.MP3` (client-side `lamejs`).

## Usage
Just open `index.html` in any modern browser or host it directly on **GitHub Pages**.

> ⚠️ **Headphone Warning:** Lower your volume before previewing heavily boosted tracks!
