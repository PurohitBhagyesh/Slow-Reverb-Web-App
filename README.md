<h1>🎵 Slow & Reverb Studio</h1>

A browser-based audio studio for creating aesthetic slowed + reverb and lo-fi versions of music.

## Contents

- [Links](#links)
- [Features](#features)
- [Supported audio](#supported-audio)
- [Presets](#presets)
- [Audio processing](#audio-processing)
- [Privacy](#privacy)
- [Run locally](#run-locally)
- [Preview](#preview)
- [Built with](#built-with)
- [Try it](#try-it)
- [Developer](#developer)

## Links

[🌐 **Open Live App**](https://slowreverb.netlify.app)

[📂 **Browse this repository**](https://github.com/PurohitBhagyesh/Slow-Reverb-Web-App)

## Features

* 🐌 Slow down audio
* 🎚️ Pitch manipulation
* 🌊 Stereo algorithmic reverb
* ⏱️ Pre-delay control
* 🏛️ Decay / room-size control
* 📻 Low-pass filter
* 🔊 808 bass boost
* 🎧 Real-time preview
* 📊 Audio spectrum visualization
* 🔮 Aesthetic presets
* 💾 16-bit Stereo PCM WAV export
* 🔒 100% client-side processing

## Supported audio

Input

* MP3
* WAV
* FLAC
* M4A
* OGG
* AAC

Output

WAV — 16-bit Stereo PCM

The processed audio can be downloaded directly as a WAV file.

## Presets

* 🌙 Classic Slowed
* 🏎️ Midnight Drive
* 🌌 Spaced Out
* 🌧️ Bedroom Muffled
* ☕ Lo-Fi Chill
* 📼 Chopped & Screwed

## Audio processing

The app provides controls for:

* Speed / pitch
* Wet / dry reverb
* Decay / room size
* Pre-delay
* Low-pass filtering
* 808 bass boost

## Privacy

Audio processing happens directly in the browser. Your audio does not need to be uploaded to a server for processing.

## Run locally

The app is a static HTML, CSS, and JavaScript site. From the repository root:

```sh
cd "Slow and reverb web app"
python3 -m http.server 8000
```

Open [http://localhost:8000](http://localhost:8000). No package installation or server-side audio processing is required.

## Preview

![Slow & Reverb Studio](preview.png)

## Built with

* HTML
* CSS
* JavaScript
* Web Audio / DSP technologies
* Netlify

## Try it

No installation required.

Open the app in your browser:

👉 https://slowreverb.netlify.app

Upload your audio, adjust the effects, preview the result, and export the processed audio as WAV.

## Developer

Bhagyesh Purohit

Built as a web audio and DSP project.
