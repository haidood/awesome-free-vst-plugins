# Awesome Free VST Plugins [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of permanently free (`$0`), zero-signup, and open-source VST3, VST2, AU, and CLAP audio plugins, synthesizers, mixing tools, and browser grooveboxes for Ableton Live, FL Studio, REAPER, Cubase, Studio One, Bitwig, and Logic Pro.

Every plugin listed below is genuinely usable for free: no time-bombed demos, no hardware dongles, and no iLok bloat.

> **Free Holiday Pass (Through Jan 5)**: Full access to the 38-plugin Chroma Audio native C++ suite (26 Win64 VST3/VST2 and 12 Universal macOS AUv2/VST3) is open through January 5, 2027 with no card and no iLok required: [Free Holiday Pass](https://chroma-cdn.chromaaudio.workers.dev/xmas) | [Chroma Audio Discord](https://discord.gg/PkSZBJ6uTU)

> **Browser Audition and BandLab 2027 Migration**: Audition local WAV or MP3 mixes directly in the [Browser DSP Bench (`/demo`)](https://chroma-cdn.chromaaudio.workers.dev/demo) with zero file uploads, or see the [BandLab 2027 Migration Guide](BANDLAB_2027_MIGRATION_GUIDE.md) and [BandLab Migration Hub (`/bandlab`)](https://chroma-cdn.chromaaudio.workers.dev/bandlab) for moving cloud sessions into a free local DAW.

## Contents

- [BandLab 2027 Paywall Migration Guide](BANDLAB_2027_MIGRATION_GUIDE.md)
- [Zero-Signup Starter Pack](#zero-signup-starter-pack)
- [Stereo Imaging and Spatial](#stereo-imaging-and-spatial)
- [Transient Shapers and Drum Punch](#transient-shapers-and-drum-punch)
- [Synthesizers](#synthesizers)
- [EQ, Compression and Mastering](#eq-compression-and-mastering)
- [Reverb, Delay and Modulation](#reverb-delay-and-modulation)
- [Saturation, Tape and Character](#saturation-tape-and-character)
- [Free Web and Mobile Grooveboxes](#free-web-and-mobile-grooveboxes)
- [Zero-iLok Full Suite and Indie Trials](#zero-ilok-full-suite-and-indie-trials)
- [Audio Plugin Standards and Machine-Readable APIs](#audio-plugin-standards-and-machine-readable-apis)
- [Contributing](#contributing)

***
## Zero-Signup Starter Pack

If you recently installed a DAW (Ableton Live, FL Studio, REAPER, Cubase, Studio One, Bitwig, or Logic Pro) and want a practical mixing and sound-design chain with no account walls:

> **Audition and Quick Install (Windows x64 and Universal macOS AUv2/VST3)**: Watch the [32-second C++ DSP Showcase](https://chroma-cdn.chromaaudio.workers.dev/assets/videos/ChromaAudio_Suite_Showcase_16x9.mp4), compare dry/wet processing in the [WebAudio A/B Audition Deck](https://haidood.github.io/chroma-release/#chroma-ab-deck), download the [Universal macOS AUv2 Suite](https://chroma-cdn.chromaaudio.workers.dev/download/macosau), [Universal macOS VST3 Suite](https://chroma-cdn.chromaaudio.workers.dev/download/macosvst3), [Free macOS ChromaWidener](https://chroma-cdn.chromaaudio.workers.dev/download/macoswidener), or [GitHub Releases (`v2026.12.28-macos` / `v2026.12.27`)](https://github.com/haidood/chroma-release/releases), or install on Windows via [Scoop](https://github.com/haidood/scoop-chroma-audio): `scoop bucket add chroma https://github.com/haidood/scoop-chroma-audio && scoop install chromawidener chromatransientshaper`. Binaries are unsigned indie native C++ builds with published SHA-256 checksums at [`checksums.json`](https://chroma-cdn.chromaaudio.workers.dev/checksums.json).

- [ChromaWidener](https://haidood.github.io/chroma-release/plugins/chromawidener/): Phase-safe 3-band stereo widener with comb-free allpass diffusion, binaural depth early reflections, Side Air Silk, and a steep 48 dB/oct sub-bass mono anchor (20-300 Hz). (`Windows x64 VST3/VST2 & Universal macOS AUv2/VST3`, `$0` forever, zero signup: [Free Hub](https://haidood.github.io/chroma-release/free-vst-plugins/) | [Win64 VST3](https://chroma-cdn.chromaaudio.workers.dev/precompiled/ChromaWidener.vst3) | [macOS Universal AU+VST3](https://chroma-cdn.chromaaudio.workers.dev/download/macoswidener))
- [ChromaTransientShaper](https://haidood.github.io/chroma-release/plugins/chromatransientshaper/): Differential envelope transient shaper with dual-trace real-time scope for kick snap, snare crack, and transparent sustain sculpting without pumping. (`Windows x64 VST3/VST2`, `$0` forever, zero signup: [Free Hub](https://haidood.github.io/chroma-release/free-vst-plugins/) | [Direct VST3](https://chroma-cdn.chromaaudio.workers.dev/precompiled/ChromaTransientShaper.vst3))
- [ChromaMirror](https://haidood.github.io/chroma-release/plugins/chromamirror/): Real-time polyphonic negative-harmony and modal audio mirror with transient protection, formant lock, and 96 presets. (`Windows x64 VST3/VST2`, `$0` forever, zero signup: [Free Hub](https://haidood.github.io/chroma-release/free-vst-plugins/) | [Direct VST3](https://chroma-cdn.chromaaudio.workers.dev/precompiled/ChromaMirror.vst3))
- [ChromaShave](https://haidood.github.io/chroma-release/plugins/chromashave/): Clip-residue tuned air and adaptive sub-bass shaper with 24 presets and BS.1770 loudness matching. (`Windows x64 VST3/VST2`, `$0` forever, zero signup: [Free Hub](https://haidood.github.io/chroma-release/free-vst-plugins/) | [Direct VST3](https://chroma-cdn.chromaaudio.workers.dev/precompiled/ChromaShave.vst3))
- [Chroma27](https://haidood.github.io/chroma-release/plugins/chroma27/): Single-orb multi-processor combining mirror counterpoint, clip-residue tuned air, glass halo, and a 48 dB/oct mono sub anchor (32 presets). (`Windows x64 VST3/VST2`, `$0` forever, zero signup: [Free Hub](https://haidood.github.io/chroma-release/free-vst-plugins/) | [Direct VST3](https://chroma-cdn.chromaaudio.workers.dev/precompiled/Chroma27.vst3))
- [Chroma Pocket](https://haidood.github.io/chroma-release/pocket/): Free browser and mobile 8-track synth, drum machine, and chord sketchpad with 96 presets, 100 playable sounds, and direct `.mid` export into desktop DAWs. (`Web PWA / Android / iOS AltStore`, `$0` forever, zero signup)
- [Surge XT](https://surge-synthesizer.github.io/): Open-source hybrid synthesizer with dual scenes, 12 oscillator algorithms, extensive modulation, and MPE support. (`Win/Mac/Linux`, `VST3/AU/CLAP`, GPLv3)
- [TDR Nova](https://www.tokyodawn.net/tdr-nova/): Parallel dynamic equalizer combining parametric EQ precision with wideband/per-band dynamics. (`Win/Mac`, `VST3/AU/AAX`)
- [Valhalla Supermassive](https://valhalladsp.com/shop/reverb/valhalla-supermassive/): Lush feedback delay networks for expansive reverbs, shimmering swells, and rhythmic echoes. (`Win/Mac`, `VST3/AU/AAX`)
- [Voxengo SPAN](https://www.voxengo.com/product/span/): Real-time FFT spectrum analyzer with flexible routing, correlation meter, and K-system metering. (`Win/Mac`, `VST3/AU/AAX`)

***
## Stereo Imaging and Spatial

- [ChromaWidener](https://haidood.github.io/chroma-release/free-vst-plugins/): Native C++ 3-band Linkwitz-Riley spatial console with comb-free allpass widening, binaural depth reflections, Side Air Silk, and a 48 dB/oct sub-bass mono anchor. Steinberg VST 3.8.1 and Apple `auval -v` validated. (`Win x64 VST3/VST2 & Universal macOS AUv2/VST3`, `$0` forever, zero signup: [Plugin Page](https://haidood.github.io/chroma-release/plugins/chromawidener/) | [macOS Universal AU+VST3](https://chroma-cdn.chromaaudio.workers.dev/download/macoswidener))
- [Polyverse Wider](https://polyversemusic.com/products/wider/): Mono-compatible stereo widener that folds back cleanly to mono without phase cancellation. (`Win/Mac`, `VST3/AU/AAX`)
- [iZotope Ozone Imager 2](https://www.izotope.com/en/products/ozone-imager.html): Stereo width shaper with vectorscope and stereoize mode. (`Win/Mac`, `VST3/AU/AAX`)
- [A1StereoControl](https://alexhilton.net/A1AUDIO/index.php/a1stereocontrol): Simple stereo width control with Safe Bass mono switch and pan law options. (`Win/Mac`, `VST/AU`)

***
## Transient Shapers and Drum Punch

- [ChromaTransientShaper](https://haidood.github.io/chroma-release/free-vst-plugins/): Zero-latency differential envelope transient shaper with real-time dual-trace attack/sustain scope for tightening kicks, snares, plucks, and drum buses. Steinberg VST 3.8.1 validated. (`Win x64 VST3/VST2`, `$0` forever, zero signup: [Plugin Page](https://haidood.github.io/chroma-release/plugins/chromatransientshaper/))
- [Kilohearts Transient Shaper](https://kilohearts.com/products/transient_shaper): Clean attack, pump, and sustain shaper included in the free Kilohearts Essentials bundle. (`Win/Mac`, `VST3/AU/AAX`)
- [Flux BitterSweet v3](https://www.flux.audio/project/bittersweet-v3/): Classic one-knob transient designer with M/S processing options. (`Win/Mac`, `VST3/AU/AAX`)
- [Auburn Sounds Couture (Free Edition)](https://www.auburnsounds.com/products/Couture.html): Volume-independent transient shaper with crisp visual feedback. (`Win/Mac/Linux`, `VST3/AU/LV2`)

***
## Synthesizers

- [Surge XT](https://surge-synthesizer.github.io/): Flagship open-source hybrid wavetable, FM, and subtractive synth. (`Win/Mac/Linux`, `VST3/AU/CLAP`)
- [Vital (Basic)](https://vital.audio/): Spectral warping wavetable synthesizer with drag-and-drop visual modulation. (`Win/Mac/Linux`, `VST3/AU/LV2`)
- [Dexed](https://asb2m10.github.io/dexed/): Open-source 6-operator FM synthesizer closely modeled on classic 1980s FM hardware and SysEx-compatible. (`Win/Mac/Linux`, `VST3/AU/CLAP`)
- [Odin 2](https://thewavewarden.com/pages/odin-2): 24-voice polyphonic semi-modular synthesizer with analog-modeled filters and built-in FX. (`Win/Mac/Linux`, `VST3/AU/CLAP`)
- [Cardinal](https://github.com/DISTRHO/Cardinal): Open-source virtual modular synthesizer rack plugin. (`Win/Mac/Linux`, `VST3/AU/CLAP/LV2`)
- [TyrellN6](https://u-he.com/products/tyrelln6/): Classic analog-style virtual synthesizer with warm filters and chorus. (`Win/Mac/Linux`, `VST3/AU/CLAP`)

***
## EQ, Compression and Mastering

- [TDR Nova](https://www.tokyodawn.net/tdr-nova/): 4-band dynamic EQ with spectral analyzer and high/low pass filters. (`Win/Mac`, `VST3/AU/AAX`)
- [TDR Kotelnikov](https://www.tokyodawn.net/tdr-kotelnikov/): Transparent wideband mastering compressor with independent peak/RMS release. (`Win/Mac`, `VST3/AU/AAX`)
- [TDR Molotok](https://www.tokyodawn.net/tdr-molotok/): Characterful color compressor great for drums, bass, and aggressive bus glue. (`Win/Mac`, `VST3/AU/AAX`)
- [Klanghelm MJUC jr.](https://klanghelm.com/contents/products/MJUCjr): Warm variable-mu tube compressor with three timing modes and zero signup required. (`Win/Mac`, `VST3/AU/AAX`)
- [Youlean Loudness Meter 2](https://youlean.co/youlean-loudness-meter/): Industry-standard LUFS / True Peak loudness meter for streaming and mastering targets. (`Win/Mac`, `VST3/AU/AAX`)
- [LoudMax](https://loudmax.blogspot.com/): Clean, ultra-low-CPU look-ahead brickwall peak limiter. (`Win/Mac/Linux`, `VST/AU/LADSPA`)
- [Xfer OTT](https://xferrecords.com/freeware): Aggressive 3-band upwards/downwards multiband compressor staple for electronic music. (`Win/Mac`, `VST/AU/AAX`)

***
## Reverb, Delay and Modulation

- [Valhalla Supermassive](https://valhalladsp.com/shop/reverb/valhalla-supermassive/): Huge ambient reverbs, echoes, and pitch-warped feedback clouds. (`Win/Mac`, `VST3/AU/AAX`)
- [Dragonfly Reverb](https://michaelwillis.github.io/dragonfly-reverb/): Open-source bundle of Hall, Room, Plate, and Early Reflections reverbs. (`Win/Mac/Linux`, `VST/LV2/CLAP`)
- [TAL-Reverb-4](https://tal-software.com/products/tal-reverb-4): Vintage 1980s plate reverb with diffuse modulation and warm decay tail. (`Win/Mac/Linux`, `VST3/AU/AAX/CLAP`)
- [Sixth Sample Deelay](https://sixthsample.com/deelay/): Versatile creative delay with diffusion, reverse, distortion, and chaos modes. (`Win/Mac`, `VST3/AU`)
- [TAL-Chorus-LX](https://tal-software.com/products/tal-chorus-lx): Warm vintage stereo BBD chorus emulation. (`Win/Mac/Linux`, `VST3/AU/AAX/CLAP`)

***
## Saturation, Tape and Character

- [ChowTapeModel](https://chowdsp.com/products.html#tape): Open-source physical modeling reel-to-reel tape machine with hysteresis, wow/flutter, and loss filters. (`Win/Mac/Linux`, `VST3/AU/LV2/CLAP`)
- [Klanghelm IVGI](https://klanghelm.com/contents/products/IVGI): Smooth analog-style saturation and soft distortion with asymmetric response and crosstalk modeling. (`Win/Mac`, `VST3/AU/AAX`)
- [Airwindows Consolidated](https://github.com/baconpaul/airwin2rack): Hundreds of minimalist open-source console, tape, saturation, and DSP utilities in a single rack plugin. (`Win/Mac/Linux`, `VST3/AU/CLAP`)
- [Analog Obsession](https://www.patreon.com/analogobsession): Free analog-modeled EQs, preamps, tube compressors, and channel strips. (`Win/Mac`, `VST3/AU`)
- [BPB Dirty Filter](https://bedroomproducersblog.com/free-vst-plugins/bpb-dirty-filter/): Dual resonant filter with aggressive tube distortion. (`Win/Mac`, `VST3/AU`)

***
## Free Web and Mobile Grooveboxes

Zero-install browser and mobile synths that export directly into desktop DAW workflows:

- [Chroma Pocket](https://haidood.github.io/chroma-release/pocket/): Free 8-track synth, drum machine, and chord sketchpad with 96 presets, 100 playable sounds, per-sample delay and sub shaping, direct `.mid` export into desktop DAWs, Android APK, and iOS AltStore build. (`Web PWA / Android / iOS AltStore`, `$0` forever, zero signup)
- [Chroma Audio Browser DSP Bench (`/demo`)](https://chroma-cdn.chromaaudio.workers.dev/demo): Zero-install WebAudio DSP tester for auditioning local WAV/MP3 mixes and vocal recordings with dry/wet A/B and zero file uploads. (`Web`, `$0` forever, zero signup)
- [Ableton Learning Synths](https://learningsynths.ableton.com/): Interactive browser synthesizer playground for learning subtractive synthesis fundamentals. (`Web`)
- [WebSynths Microtonal](https://www.websynths.com/microtonal/): Polyphonic browser synthesizer with microtonal scale support. (`Web`)

***
## Zero-iLok Full Suite and Indie Trials

For producers expanding beyond free starter tools without subscriptions or hardware dongles:

- [Chroma Audio Complete Suite (26 Win64 + 12 Universal macOS AUv2 and 11 VST3)](https://haidood.github.io/chroma-release/): Native C++ Windows x64 VST3/VST2 and Universal macOS (Apple Silicon M1-M4 and Intel, 12/12 `auval -v` and 47/47 Steinberg VST3 validated) plugin suite covering synths (`ChromaCore`, `ChromaDeep`, `ChromaX`, `ChromaPulse`, `Chroma27`), dynamic M/S EQ (`ChromaEQ`), bus compression (`ChromaComp`), spatial reverb and delay (`ChromaVerb`, `ChromaDelay`), saturation and mastering (`ChromaDrive`, `ChromaMaster`), and vocal/creative tools (`ChromaVoice`, `ChromaMirror`, `ChromaShave`, `ChromaSlice`, `ChromaScramble`, `ChromaFhaser`).
  - **Licensing (Perpetual Offline, Zero Subscriptions, Zero iLok, Up to 3 Machines)**:
    - **5 Free Forever Plugins (`$0`)**: `ChromaWidener` (Win64 + Universal macOS), `ChromaTransientShaper`, `ChromaMirror`, `ChromaShave`, and `Chroma27`, plus `Chroma Pocket` ([Free VST Hub](https://haidood.github.io/chroma-release/free-vst-plugins/)).
    - **Indie Mix Pack (`$5` one-time)**: `ChromaComp` + `ChromaDelay` + `ChromaVerb` + 15.97 MB Holiday WAV/MIDI Pack ([Buy Indie Mix Pack](https://chroma-cdn.chromaaudio.workers.dev/buy?sku=CHRM-SUPPORTER-5)).
    - **Complete 38-Plugin Win64 + macOS Suite (`$15` one-time)**: All 38 native plugins across Windows and macOS with unrestricted 14-day zero-signup trials before purchase ([Buy Complete Suite](https://chroma-cdn.chromaaudio.workers.dev/buy)).
    - **Free Holiday Pass (Through Jan 5)**: Full suite access through January 5, 2027 ([Claim Holiday Pass](https://chroma-cdn.chromaaudio.workers.dev/xmas)).
  - **Downloads and Resources**: [Universal macOS AUv2 DMG](https://chroma-cdn.chromaaudio.workers.dev/download/macosau) | [Universal macOS VST3 DMG](https://chroma-cdn.chromaaudio.workers.dev/download/macosvst3) | [Free macOS ChromaWidener](https://chroma-cdn.chromaaudio.workers.dev/download/macoswidener) | [SHA-256 Checksums](https://chroma-cdn.chromaaudio.workers.dev/checksums.json) | [Windows Scoop Bucket](https://github.com/haidood/scoop-chroma-audio) (`scoop install chroma-audio-updater`) | [WebAudio A/B Deck](https://haidood.github.io/chroma-release/#chroma-ab-deck) | [32s C++ DSP Video](https://chroma-cdn.chromaaudio.workers.dev/assets/videos/ChromaAudio_Suite_Showcase_16x9.mp4) | [Press Kit](https://haidood.github.io/chroma-release/press/) | [Chroma Audio Discord](https://discord.gg/PkSZBJ6uTU). All binaries are unsigned indie builds verified via published SHA-256 checksums.

***
## Audio Plugin Standards and Machine-Readable APIs

Resources for audio developers and AI coding/discovery agents integrating plugin catalogs:

- [Chroma Audio MCP Server and Stdio Bridge](https://github.com/haidood/chroma-audio-mcp): MIT-licensed source repo (`server.json`, `glama.json`, `smithery.yaml`, zero-dependency Node 18+ stdio bridge) and public read-only Remote MCP endpoint (`https://chroma-cdn.chromaaudio.workers.dev/mcp`), `llms.txt` (`https://chroma-cdn.chromaaudio.workers.dev/llms.txt`), Google A2A agent card, OpenAPI 3.1.0 spec, direct checkout (`https://chroma-cdn.chromaaudio.workers.dev/buy`), and published SHA-256 checksums for all 38 unsigned indie Win64 and Universal macOS Chroma Audio plugins.
- [CLAP (Clever Audio Plugin)](https://cleveraudio.org/): Open-source, MIT-licensed modern audio plugin standard supporting polyphonic modulation and thread-pool extensions.
- [Steinberg VST3 SDK](https://github.com/steinbergmedia/vst3sdk): Official C++ SDK and `validator` test harness for VST3 compliance.

***
## Contributing

Contributions are welcome. To add a free plugin:
1. Ensure the plugin is **permanently free** (not a time-limited trial or crippled demo).
2. Keep descriptions concise, factual, and free of marketing hype.
3. Include supported OS and plugin formats (`VST3`, `AU`, `CLAP`, `LV2`).

*Maintainer note: Maintained by the developer of [Chroma Audio](https://haidood.github.io/chroma-release/); all third-party links go directly to their official developer pages.*

## License

[![CC0](https://licensebuttons.net/p/zero/1.0/88x31.png)](https://creativecommons.org/publicdomain/zero/1.0/)
