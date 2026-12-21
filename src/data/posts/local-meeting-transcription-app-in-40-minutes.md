---
title: "I Built a Local Transcription App Live in 40 Minutes"
date: "2026-12-21"
readTime: "5 min read"
summary: "How I built Voice Capture, a GTK4 and whisper.cpp meeting transcription app, live in 40 minutes using /grill-me, PipeWire, and zero cloud subscriptions."
tags: ["Build Log", "Philosophy"]
videoUrl: "https://www.youtube-nocookie.com/embed/-LVd9uFGGNY"
---

# I Built a Local Transcription App Live in 40 Minutes

At the start of the stream, I read a note I had written down right before hitting record: "Solve a problem. For yourself."

Engineers spend most of their week fixing problems that belong to a company or a roadmap. It is easy to forget you can point the same habits at small annoyances on your own laptop. This was one of those builds: [Voice Capture](https://github.com/OhYash/VoiceCapture), a single-screen GTK4 and libadwaita desktop app for local meeting transcription, built start to finish in a 40-minute live stream.

I streamed it originally on [Twitch](https://www.twitch.tv/ohy4sh) and uploaded the recording to YouTube as [Solve Your Own Problems First | Live AI Transcription App Demo](https://www.youtube.com/watch?v=-LVd9uFGGNY).

![The finished Voice Capture single-screen GTK4 and libadwaita dashboard](/images/posts/local-transcription/voice-capture-dashboard.png)

---

## Why not just pay for a transcription tool?

Almost every meeting transcription tool today asks for a monthly subscription and a copy of your audio sitting on someone else's server.

Open-weight speech models already exist. You can run one locally on your own machine and skip API keys, usage limits, and recurring bills. I already had a Whisper model (`ggml-tiny.en.bin`) sitting on disk in `~/.cache/hyperframes/whisper/models/`, along with PipeWire and `ffmpeg`. For a personal utility, paying a SaaS subscription to call a model that already lives on my laptop makes no sense to me.

The design stayed intentionally narrow:

- Capture one or more PipeWire sources at once, typically a microphone input and a speaker monitor.
- Record cleanly first and transcribe after clicking Stop, instead of risking dropped audio trying to keep up in real time.
- Keep everything local with zero external API calls.

Recording first and transcribing later was a deliberate tradeoff. During a meeting I am talking and listening, not watching live captions scroll by. Waiting until the end guarantees the audio is complete before `whisper-cli` starts processing it.

---

## Notes first, `/grill-me` second

Before opening the agent, I dictated a short `notes.txt` describing what I wanted: capture speakers and mic from one GTK dashboard, keep the output folder in a config file instead of building a settings page, show the save path read-only on the dashboard, and tag every transcript line with timestamps and a reusable source variable.

Instead of asking the agent to start coding right away, I ran `notes.txt` through Google Antigravity (on Gemini Helium) with the `/grill-me` skill. That skill makes the agent inspect the environment and interview me one question at a time to surface missing context before writing a plan.

![Antigravity CLI running /grill-me after checking PipeWire, GTK4, whisper.cpp-vulkan, and the cached Whisper model](/images/posts/local-transcription/grill-me-first-question.jpg)

It picked up PipeWire 1.6.11, Python 3 with GTK4 and libadwaita, an existing `whisper.cpp-vulkan 1.8.3-2` binary, and the cached `ggml-tiny.en.bin` model automatically. Then it walked me through the design choices that landed in `SPEC.md`:

- Python 3 + GTK4 + libadwaita (`PyGObject`), with standard library only beyond system GTK and PipeWire.
- Post-stop transcription via `whisper-cli`, leaving raw transcript text untouched aside from chronological sorting and source tagging.
- Semantic source aliases (`MIC` and `SPK`, or `MIC1`/`MIC2`/`SPK1`/`SPK2` when selecting more than one of a kind).
- Dual timestamps on every line: relative to recording start and wall-clock time (`[HH:MM:SS | HH:MM:SS]`).
- Plain-text output in `<output_dir>/<timestamp>.txt`, with raw 16 kHz mono WAV files kept under `<output_dir>/audio/<timestamp>/<alias>.wav` by default (`keep_audio = true` in `~/.config/voicecapture/config.toml`) and always preserved if transcription fails.
- Last selected sources stored separately in `~/.local/state/voicecapture/state.json` so the UI never overwrites `config.toml`.
- Pause/Resume, Refresh sources, Open folder, Open latest transcript, and a close-while-active confirm dialog (Stop & Transcribe, Discard & Quit, or Cancel).

One workflow detail from the stream that paid off: after the full `/grill-me` interview, I let the agent write `SPEC.md` and then switched to a fresh context window to implement it. Keeping the build session clean avoids dragging long interview transcripts into code generation.

---

## Two snags worth documenting

The build itself finished quickly. The two real technical issues came from Arch Linux packaging and PipeWire routing.

### 1. Replacing AUR `whisper.cpp-vulkan` with official `whisper-cpp`

On the first test run, `whisper-cli` failed to start because my older AUR installation (`whisper.cpp-vulkan 1.8.3-2` and `llama.cpp-vulkan b8210-1`) had drifted out of sync with the system `ffmpeg` libraries (`libavformat`).

Since Arch now ships `whisper-cpp` directly in the Extra repository, switching off the stale AUR packages fixed it without doing a full system upgrade live on stream:

```bash
# Remove the older AUR packages (137.31 MiB)
sudo pacman -Rns llama.cpp-vulkan whisper.cpp-vulkan

# Install the official Arch Extra package (ggml 1.2.0-3 + whisper-cpp 1.9.5-2, 22.10 MiB installed)
sudo pacman -S whisper-cpp
```

![Removing llama.cpp-vulkan and whisper.cpp-vulkan from the AUR and installing whisper-cpp 1.9.5-2 from Arch Extra](/images/posts/local-transcription/install-whisper-cpp.jpg)

Skipping `pacman -Syu` kept the stream moving, and `whisper-cpp 1.9.5-2` worked cleanly against the existing system setup.

### 2. Capturing speaker monitors on PipeWire 1.6

For output monitor sources, passing the `.monitor` name directly to `pw-record --target` silently falls back to the default microphone on PipeWire 1.6 instead of capturing speaker output.

Voice Capture strips `.monitor` to target the underlying sink and passes `-P '{ stream.capture.sink = true }'` explicitly:

```bash
pw-record \
  --target bluez_output.30_21_93_85_71_3A.1 \
  -P '{ stream.capture.sink = true }' \
  --rate 16000 --channels 1 --format s16 \
  spk.wav
```

Recording directly at 16 kHz mono 16-bit PCM matches Whisper's expected input format without an extra conversion pass. On stop, `pw-record` receives `SIGINT` so WAV headers finalize cleanly, and Pause/Resume simply starts a new segment per source while shifting timestamps on merge so both clocks stay accurate.

---

## Live demo: mic, pause/resume, and Tom Scott

With `whisper-cpp 1.9.5-2` installed, I ran `./run.sh`, selected both my camera mic (`Kreo Owl Camera Analog Stereo`) and my speaker monitor (`Monitor of MZ-915`), and hit Start.

![Voice Capture actively recording 2 audio sources with Pause and Stop controls](/images/posts/local-transcription/testing-speaking-into-the-mic.jpg)

To test all three requirements in one pass, I spoke into the mic, hit Pause, spoke a throwaway line that should be skipped, hit Resume, and played a Tom Scott video to verify speaker capture.

![Playing a Tom Scott video through the output sink to verify speaker monitor capture live](/images/posts/local-transcription/testing-video-playback-on-yt-capture.jpg)

After stopping, the app transcribed both tracks, merged them chronologically, and wrote a 1.7 KB transcript right beside the `audio/` folder in `~/Documents/VoiceCapture`.

![GNOME Files showing the generated transcript file alongside the audio directory in ~/Documents/VoiceCapture](/images/posts/local-transcription/transcript-file-in-finemanager.jpg)

Here is what the merged output looked like in the text editor:

![The generated plain-text transcript showing MIC and SPK source headers, dual timestamps, and merged lines](/images/posts/local-transcription/transcription-in-text-editor.jpg)

Two honest observations straight from that first test:

- `ggml-tiny.en.bin` is a weak model, and it shows. It transcribed "Yash" as "the eye share", "resume" as "Brazil", and "hovercraft" as "whole cut" on one track and "hovercraft bat" on the other. I do not mind for a first build because switching to a larger model is a single line change (`whisper_model`) in `~/.config/voicecapture/config.toml`.
- Because I tested without headphones, my camera mic physically heard Tom Scott playing out of my speakers, so lines like "which was lucky because I was there to see a hovercraft" appeared under both `SPK` and `MIC`. In an actual meeting with headphones on, those two tracks stay separated.

---

## Running it yourself

The code, `SPEC.md`, unit tests, and optional `.desktop` launcher are on GitHub at [OhYash/VoiceCapture](https://github.com/OhYash/VoiceCapture). Running it locally takes a working `whisper-cli`, PipeWire, and GTK4:

```bash
git clone https://github.com/OhYash/VoiceCapture.git
cd VoiceCapture
./run.sh
```

On first launch it writes `~/.config/voicecapture/config.toml`:

```toml
output_dir = "~/Documents/VoiceCapture"
keep_audio = true
whisper_bin = "/usr/bin/whisper-cli"
whisper_model = "~/.cache/hyperframes/whisper/models/ggml-tiny.en.bin"
language = "en"
```

Useful software does not need a weekend marathon, a cloud vendor, or another monthly plan. Write down the exact problem you have, lock the spec before writing code, ship the smallest local version that solves it, and swap in better models later if you actually care to.
