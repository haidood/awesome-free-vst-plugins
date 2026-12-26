# BandLab 2027 Migration Guide: Move Your Tracks to a Free Local DAW and Offline Plugins

Starting **January 22, 2027**, BandLab Studio moves core project editing behind paid subscription tiers, cutting free accounts off from editing their own cloud sessions. If you built songs, beats, or vocal demos inside BandLab, you can pull every track onto your own drive before the cutoff and move into a permanent, offline local studio with zero monthly fees, zero ads, and zero cloud lock-in.

This community guide covers the exact stem export workflow, free desktop DAW replacements across Windows, macOS, and Linux, permanently free offline VST3/AU/CLAP plugins, and a free phone/browser beat studio for mobile sketching.

For an interactive checklist, direct installer downloads, and a local browser audio audition bench, see the [BandLab Migration Hub (`/bandlab`)](https://chroma-cdn.chromaaudio.workers.dev/bandlab) and the [Browser DSP Bench (`/demo`)](https://chroma-cdn.chromaaudio.workers.dev/demo).

## Contents

- [1. Export Your BandLab Projects Before January 22, 2027](#1-export-your-bandlab-projects-before-january-22-2027)
- [2. Free Local Desktop DAW Replacements](#2-free-local-desktop-daw-replacements)
- [3. Import Your Exported BandLab Stems Cleanly](#3-import-your-exported-bandlab-stems-cleanly)
- [4. Permanently Free Offline Plugin Stack (VST3, AU, CLAP)](#4-permanently-free-offline-plugin-stack-vst3-au-clap)
- [5. Free Mobile and Browser Beat Studio Replacement](#5-free-mobile-and-browser-beat-studio-replacement)
- [6. Replacing BandLab Built-In FX and Cloud Mastering Locally](#6-replacing-bandlab-built-in-fx-and-cloud-mastering-locally)
- [7. Offline Verification Checklist](#7-offline-verification-checklist)

## 1. Export Your BandLab Projects Before January 22, 2027

Do not rely on cloud project archives remaining editable after the cutoff. Export uncompressed WAV files and MIDI data for every song you care about.

### Step-by-Step Stem Rescue Workflow

1. **Open each project in BandLab Studio** on a desktop browser (Chrome, Edge, Firefox, or Safari) where multi-file downloads are easiest to organize.
2. **Write down project metadata first**: note the exact **BPM**, **time signature**, and **musical key** in your local folder name, for example `2026-12_NightDrive_128BPM_Fmin`.
3. **Export a reference mixdown WAV**: open `File -> Download -> Mixdown As -> WAV`. Keep this stereo bounce as your alignment and balance reference once you move to a desktop DAW.
4. **Export individual track stems**: open `File -> Download -> Tracks` to pull separate uncompressed WAV stems for every audio and virtual instrument track. All exported stems start at bar 1, which keeps every vocal take, drum layer, and synth aligned automatically.
5. **Save dry versions of heavy FX tracks**: if a vocal or guitar track uses BandLab reverb or heavy compression you might want to redo later, temporarily bypass the track FX chain and download a dry copy labeled `_DRY.wav`.
6. **Export MIDI patterns**: right-click each virtual instrument or drum MIDI region and choose **Export as MIDI** (`.mid`). MIDI files let you swap synths, change drum kits, and tweak chords freely in any local DAW.
7. **Keep two offline copies**: store your exported folders on your main drive and mirror them onto an external USB drive or secondary local disk.

### Audition Your Exported WAV Before Installing Anything

To hear how offline studio processing handles your exported BandLab mixdown before installing desktop software, drop your local `.wav` or `.mp3` bounce into the [Browser DSP Bench (`/demo`)](https://chroma-cdn.chromaaudio.workers.dev/demo). Audio runs 100% locally in your browser via WebAudio with zero file upload, allowing instant `DRY` vs `WET` comparison.

## 2. Free Local Desktop DAW Replacements

Every DAW below runs locally on your own computer with full project ownership and supports standard offline audio plugins.

- **[Tracktion Waveform Free](https://www.tracktion.com/products/waveform-free)** (`Windows / macOS / Linux`, free forever): Full-featured multitrack DAW with unlimited audio and MIDI tracks, modern automation, and full VST3/AU plugin hosting. No track cap, no export watermarks, and no subscription. One of the closest drop-in desktop replacements for BandLab Studio.
- **[Apple GarageBand](https://www.apple.com/mac/garageband/)** (`macOS / iOS`, free forever): Pre-installed on Mac with Audio Unit (AUv2) plugin support, solid stock instruments and drum grooves, and direct project compatibility if you ever move up to Logic Pro.
- **[LMMS](https://lmms.io/)** (`Windows / macOS / Linux`, free and open source, GPLv2): Pattern-based beatmaker and synthesizer workstation with piano roll, built-in instruments, sample tracks, and Windows VST2 hosting. Ideal for beatmakers coming from loop and pattern workflows.
- **[Ardour](https://ardour.org/)** (`Windows / macOS / Linux`, open source, GPLv2): Mature multitrack recording, mixing, and MIDI DAW supporting VST3, VST2, AU, LV2, and CLAP plugins. Free to compile from source on all platforms or install directly from Linux package repositories, with optional pay-what-you-want official binaries.
- **[REAPER (Evaluation)](https://www.reaper.fm/)** (`Windows / macOS / Linux`, 60-day unrestricted evaluation, one-time $60 discounted personal license): Fast, low-CPU DAW with reliable VST3, VST2, AU, CLAP, and LV2 hosting, custom routing, and zero subscription lock-in.
- **[Audacity](https://www.audacityteam.org/)** (`Windows / macOS / Linux`, free and open source, GPLv3): Useful companion editor for trimming stems, normalizing vocal takes, and quick batch WAV/FLAC/MP3 conversions with VST3/AU/LV2 support.

## 3. Import Your Exported BandLab Stems Cleanly

Once your local DAW is installed:

1. Create a new blank project and set the DAW **BPM and time signature** to match the values you recorded from BandLab before importing any audio.
2. Disable automatic tempo warping or auto-stretching on import so bar-1 WAV stems stay bit-accurate at their native sample rate (44.1 kHz or 48 kHz).
3. Select all exported track WAV files and drag them together onto Bar 1, Beat 1 (choose "separate tracks" when prompted).
4. Place your exported BandLab stereo mixdown WAV on a muted reference track at the top of the session so you can A/B your new local mix against the original bounce.
5. Drag any exported `.mid` files onto instrument tracks and assign a free offline synth or drum plugin.
6. Save the project folder locally alongside all audio files (`Copy media into project directory`).

## 4. Permanently Free Offline Plugin Stack (VST3, AU, CLAP)

Every plugin listed here works completely offline with zero recurring fees and zero iLok dongle bloat.

### Chroma Audio 5 Free Forever Plugins (`$0`, Zero Signup, Zero iLok)

All Chroma Audio desktop plugins are unsigned indie native C++ builds validated against the official Steinberg VST 3.8.1 validator (`47/47`) and Apple `auval -v` on macOS, with zero account login required. Direct downloads and published SHA-256 checksums (`https://chroma-cdn.chromaaudio.workers.dev/checksums.json`) live on the [Chroma Audio Free VST Plugins Hub](https://haidood.github.io/chroma-release/free-vst-plugins/) and the [BandLab Migration Hub (`/bandlab`)](https://chroma-cdn.chromaaudio.workers.dev/bandlab):

1. **[ChromaWidener](https://haidood.github.io/chroma-release/plugins/chromawidener/)** (`Win64 VST3/VST2` and `Universal macOS Apple Silicon M1-M4 + Intel AUv2/VST3`, `$0` forever): Phase-safe 3-band stereo widener with comb-free allpass diffusion, binaural depth early reflections, Side Air Silk, and a 48 dB/oct sub-bass mono anchor (20 to 300 Hz). Direct [Universal macOS AU+VST3 download](https://chroma-cdn.chromaaudio.workers.dev/download/macoswidener).
2. **[ChromaTransientShaper](https://haidood.github.io/chroma-release/plugins/chromatransientshaper/)** (`Win64 VST3/VST2`, `$0` forever): Level-independent differential envelope transient shaper with dual-trace oscilloscope for tightening kick punch, snare crack, and room sustain.
3. **[ChromaMirror](https://haidood.github.io/chroma-release/plugins/chromamirror/)** (`Win64 VST3/VST2`, `$0` forever): Real-time polyphonic negative-harmony and modal audio mirror with transient protection, formant lock, and 96 presets for reshaping melodies and loops into alternate harmonic colors.
4. **[ChromaShave](https://haidood.github.io/chroma-release/plugins/chromashave/)** (`Win64 VST3/VST2`, `$0` forever): Clip-residue tuned air and adaptive sub-bass shaper with 24 presets and BS.1770 loudness matching for 808s and drums.
5. **[Chroma27](https://haidood.github.io/chroma-release/plugins/chroma27/)** (`Win64 VST3/VST2`, `$0` forever): Single-orb creative multi-processor combining mirror counterpoint, clip-residue tuned air, prime-ratio glass halo, and a 48 dB/oct mono sub anchor (32 presets).

Optional Chroma Audio expansion tiers (all perpetual offline licenses, zero subscriptions, zero iLok):
- **Indie Mix Pack (`$5` one-time)**: `ChromaComp` + `ChromaDelay` + `ChromaVerb` + 15.97 MB Holiday WAV/MIDI Pack ([Indie Mix Pack](https://chroma-cdn.chromaaudio.workers.dev/buy?sku=CHRM-SUPPORTER-5)).
- **Complete 38-Plugin Win64 + macOS Suite (`$15` one-time)**: All 26 Win64 VST3/VST2 and 12 Universal macOS AUv2/VST3 plugins ([Complete Suite](https://chroma-cdn.chromaaudio.workers.dev/buy) | [macOS AUv2 Suite](https://chroma-cdn.chromaaudio.workers.dev/download/macosau) | [macOS VST3 Suite](https://chroma-cdn.chromaaudio.workers.dev/download/macosvst3)).
- **Free Holiday Pass (Through Jan 5)**: Full suite access through January 5, 2027 with no card required ([Free Holiday Pass](https://chroma-cdn.chromaaudio.workers.dev/xmas)).

### Essential Cross-Platform Free Offline Plugins (Community Picks)

Pair the tools above with these long-standing permanently free third-party plugins to cover every role inside a full DAW session:

- **Synthesizers**: [Surge XT](https://surge-synthesizer.github.io/) (`Win/Mac/Linux`, VST3/AU/CLAP, GPLv3), [Vital Basic](https://vital.audio/) (`Win/Mac/Linux`, VST3/AU/LV2), [Dexed](https://asb2m10.github.io/dexed/) (`Win/Mac/Linux`, VST3/AU/CLAP, GPLv3), [Odin 2](https://thewavewarden.com/pages/odin-2) (`Win/Mac/Linux`, VST3/AU/CLAP).
- **EQ and Compression**: [TDR Nova](https://www.tokyodawn.net/tdr-nova/) (4-band dynamic EQ, `Win/Mac`, VST3/AU), [TDR Kotelnikov](https://www.tokyodawn.net/tdr-kotelnikov/) (mastering compressor, `Win/Mac`, VST3/AU), [Klanghelm MJUC jr.](https://klanghelm.com/contents/products/MJUCjr) (tube compressor, zero signup, `Win/Mac`, VST3/AU).
- **Reverb and Delay**: [Valhalla Supermassive](https://valhalladsp.com/shop/reverb/valhalla-supermassive/) (`Win/Mac`, VST3/AU), [Dragonfly Reverb](https://michaelwillis.github.io/dragonfly-reverb/) (open source, `Win/Mac/Linux`, VST/LV2/CLAP), [Sixth Sample Deelay](https://sixthsample.com/deelay/) (`Win/Mac`, VST3/AU).
- **Tape, Saturation, and Console Color**: [ChowTapeModel](https://chowdsp.com/products.html#tape) (open source, `Win/Mac/Linux`, VST3/AU/CLAP/LV2), [Klanghelm IVGI](https://klanghelm.com/contents/products/IVGI) (`Win/Mac`, VST3/AU), [Airwindows Consolidated](https://github.com/baconpaul/airwin2rack) (open source, `Win/Mac/Linux`, VST3/AU/CLAP).
- **Limiting and Metering**: [LoudMax](https://loudmax.blogspot.com/) (clean brickwall limiter, `Win/Mac/Linux`), [Youlean Loudness Meter 2](https://youlean.co/youlean-loudness-meter/) (LUFS and True Peak metering, `Win/Mac`, VST3/AU), [Voxengo SPAN](https://www.voxengo.com/product/span/) (real-time FFT spectrum and correlation meter, `Win/Mac`, VST3/AU).

See the full curated directory in [README.md](README.md) for additional free instruments and effects.

## 5. Free Mobile and Browser Beat Studio Replacement

If you used BandLab primarily for quick beat sketching on a phone, tablet, or browser without installing desktop software:

- **[Chroma Pocket](https://haidood.github.io/chroma-release/pocket/)** (`Web PWA / Android APK / iOS AltStore`, `$0` forever, zero signup, zero ads): Free 8-track synth, drum machine, and chord sketchpad with 96 factory grooves, 100 playable sounds, and 1-tap `.mid` export so sketches move straight into Waveform Free, GarageBand, LMMS, Ardour, or REAPER. Runs directly inside mobile Safari or Chrome (add to Home Screen for full-screen PWA use) with zero cloud account required.

## 6. Replacing BandLab Built-In FX and Cloud Mastering Locally

You do not need a cloud subscription for clean vocal chains, drum punch, or streaming-ready loudness. Here are reliable all-free local chains:

- **Vocals**: High-pass and de-ess harsh sibilance with **TDR Nova** -> smooth level with **Klanghelm MJUC jr.** -> add subtle room or hall send with **Dragonfly Reverb** -> widen doubles safely without phase collapse using **ChromaWidener**.
- **Drums and 808s**: Tighten kick and snare snap with **ChromaTransientShaper** -> add pitched top-end air and sub control with **ChromaShave** -> glue the drum bus lightly with **TDR Molotok** or **ChowTapeModel**.
- **Melody and Loop Resampling**: Flip major/minor harmonic moods in real time with **ChromaMirror** or add diffused ambient space with **Valhalla Supermassive** or **Chroma27**.
- **Local Mastering Chain (Replacing Cloud Mastering)**:
  1. **TDR Nova**: Gentle tonal balance and dynamic control on muddy low-mids (200 to 400 Hz) or harsh highs.
  2. **TDR Kotelnikov**: 1 to 2 dB of clean bus glue with slow attack and fast release.
  3. **ChromaWidener**: Lock sub-bass strictly mono below 100 to 120 Hz and gently open upper stereo width.
  4. **LoudMax**: Set output ceiling to `-1.0 dBTP` (with ISP enabled) and lower threshold until peaks are controlled without audible pumping.
  5. **Youlean Loudness Meter 2 + Voxengo SPAN**: Verify integrated loudness (roughly `-14 LUFS` for streaming or `-9` to `-11 LUFS` for club/hip-hop masters) and check stereo phase correlation stays positive.

## 7. Offline Verification Checklist

Before closing your BandLab account or walking away after January 22, 2027, verify every item below with your internet connection turned off:

- [ ] Every active BandLab song has a local folder containing bar-1 WAV stems, stereo reference mixdown WAV, and exported `.mid` files.
- [ ] Your chosen local DAW opens, plays back all stems in sync, and exports a clean 24-bit WAV bounce offline.
- [ ] Every installed VST3/AU/CLAP plugin scans and reloads saved presets with Wi-Fi disabled.
- [ ] Your project folder is backed up to a second physical drive.

Need help troubleshooting stem alignment, DAW setup, or plugin scanning? Open an issue or PR in this repository, or check the [BandLab Migration Hub (`/bandlab`)](https://chroma-cdn.chromaaudio.workers.dev/bandlab).
