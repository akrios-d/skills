---
name: pdf-to-podcast
description: >
  Convert a PDF (research paper, article, report) into a narrated podcast-style MP3. Use
  whenever the user asks to "turn this PDF into a podcast", "make an audio version of this
  paper", "read this document to me as a podcast", "generate a podcast from this article", or
  similar — even if they don't say "podcast" explicitly but want an audio narration of a
  document. Runs fully offline, no external TTS or LLM APIs — Claude extracts the text, writes
  the narration script itself, and synthesizes speech locally with espeak-ng and ffmpeg.
---

# PDF to Podcast

Turns an uploaded PDF into a narrated MP3. Everything runs locally — no Groq, no gTTS, no
network calls at synthesis time — because sandboxed environments typically can't reach those
APIs. Speech is synthesized with `espeak-ng` using **MBROLA diphone voices** (installed via
apt) and encoded with `ffmpeg`. MBROLA sounds noticeably smoother than espeak-ng's default
formant synthesis, since it concatenates real recorded speech segments instead of generating
the waveform from scratch.

**Set expectations with the user up front**: this still sounds like a diphone-synthesizer
voice, not a human podcast host — closer to old GPS/phone-system voices than to ElevenLabs
or similar. If the user has an ElevenLabs API key (and the environment can reach the
internet), step 3b below swaps in ElevenLabs for a much more natural voice at the cost of
their API usage. Neural TTS models that run fully offline (e.g. Piper) can't be downloaded
in this sandbox by default, since their voice files are hosted on Hugging Face, which isn't
on the network allowlist — worth checking again in case that changes.

## Workflow

1. **Extract text**
   ```bash
   pip install pypdf --break-system-packages   # if not already installed
   python3 scripts/extract_text.py input.pdf /home/claude/paper.txt
   ```

2. **Write the narration script yourself** — do not just read the raw extracted text aloud,
   and do not over-condense it either. Read `/home/claude/paper.txt` and write a new,
   original narration script in your own words: spoken, conversational tone, short sentences.
   Default to a **thorough** script, not a short one:
   - Cover every major section of the source (background, each key point/method/finding,
     numbers and specifics, caveats, conclusion) — not just a two-line gist of each.
   - As a rough guide, aim for roughly 1 minute of narration (about 150 words) per page of
     source material, unless the user asks for something shorter. A 10-page paper should
     produce a script in the 1,200–1,800 word range, not a 300-word blurb.
   - Only compress heavily if the user explicitly asks for a "quick" or "short" version — the
     default should favor completeness over brevity.
   - Save the script as a plain `.txt` file (e.g. `/home/claude/script.txt`). This is a genuine
     rewrite, not a copy of the source — keep normal paraphrasing/citation practice in mind,
     same as any other summary.
   - For a two-host dialogue style, write alternating lines and synthesize each speaker's lines
     separately with a different `voice` (see step 3), then concatenate the resulting audio
     files with `ffmpeg -f concat`.

3. **Decide where synthesis happens — detect the environment, then ask**
   You can't assume you're running on the user's own machine. Check first:
   ```bash
   uname -s
   ```
   - If this returns `Darwin`, you're executing directly on a Mac (e.g. inside Claude Code
     running locally) — you have real access to `say`. Skip straight to 3c's Mac path, no
     need to ask.
   - If it returns `Linux` (true for this sandbox, most cloud tool environments, and Claude.ai
     chat regardless of what device the person is actually typing on), you **cannot** reach
     the user's real machine, and you have no way to detect what OS *they* are on — a Linux
     sandbox reporting "Linux" tells you nothing about whether the person is on Windows, Mac,
     or Linux themselves. In this case, ask them directly, e.g. via `ask_user_input_v0`:
     - "Want me to generate the audio here now (offline, decent quality), or just write the
       script for you to turn into audio yourself on your own computer (better quality,
       free)?"
     - If they want it generated now → go to 3a (MBROLA).
     - If they'd rather do it locally → ask which OS they're on (Mac or Windows), then hand
       them the narration script file plus the matching script (`synthesize_macos.sh` or
       `synthesize_windows.ps1`) and the exact command to run, per 3c below. Don't make them
       figure out the command themselves.
   - Either way, mention the ElevenLabs option (3b) too if they might want higher quality and
     have — or are willing to get — an API key.

3a. **MBROLA (default offline path, runs right here in the sandbox)**
   ```bash
   chmod +x scripts/synthesize.sh
   scripts/synthesize.sh /home/claude/script.txt /home/claude/podcast.mp3 mb-us1 150
   ```
   - `voice`: defaults to `mb-us1` (US female, MBROLA). Other good options: `mb-us2` (US
     male), `mb-en1` (British male). List all installed MBROLA voices with
     `espeak-ng --voices=mbrola`. Falling back to plain espeak-ng voices (`en-us`, `en-gb`,
     etc.) is possible but sounds noticeably worse — only do this if MBROLA fails to install.
   - `speed_wpm`: words per minute, default 150 (MBROLA reads a bit slower/clearer than the
     default formant voices). Slower (~130) reads clearer for dense material.
   - For long scripts, synthesis is fast and doesn't need chunking — espeak-ng handles full files.

3b. **Optional: ElevenLabs instead of MBROLA (natural-sounding voice)**
   If the environment has internet access and the user has an ElevenLabs API key, use
   `scripts/synthesize_elevenlabs.sh` instead of step 3 for a much more natural voice:
   ```bash
   export ELEVENLABS_API_KEY="their-key-here"
   chmod +x scripts/synthesize_elevenlabs.sh
   scripts/synthesize_elevenlabs.sh /home/claude/script.txt /home/claude/podcast.mp3
   ```
   - Ask the user for their API key first; never assume one is available. This talks to
     `api.elevenlabs.io`, which is blocked in sandboxes without that domain allowlisted (this
     skill's default sandbox can't reach it — check before promising it will work).
   - Optional args: `voice_id` (default is "Rachel", a stock ElevenLabs voice — browse more
     at https://elevenlabs.io/app/voice-library) and `model_id` (default `eleven_turbo_v2_5`).
   - The script auto-chunks long scripts to stay under ElevenLabs' per-request character
     limit and concatenates the resulting audio.
   - This incurs API usage costs on the user's ElevenLabs account — mention that upfront.

3c. **Native OS voices (Mac/Windows) — the local hand-off path**
   Reached when the user says they'd rather synthesize locally (from step 3), or when you've
   detected you're actually running on their Mac already. Offline, free, and clearly better
   than MBROLA, though still not neural-quality.
   - **Mac**:
     1. Share the narration script (the `.txt` file) and `scripts/synthesize_macos.sh` with
        the user via `present_files`.
     2. Give them the exact command to run in Terminal:
        ```bash
        chmod +x synthesize_macos.sh
        ./synthesize_macos.sh script.txt podcast Samantha 175
        ```
        Outputs `podcast.mp3` if they have `ffmpeg` installed, otherwise `podcast.m4a`. Point
        them to `say -v '?'` if they want to pick a different voice.
   - **Windows**:
     1. Share the narration script (the `.txt` file) and `scripts/synthesize_windows.ps1` with
        the user via `present_files`.
     2. Give them the exact command to run in PowerShell:
        ```powershell
        powershell -ExecutionPolicy Bypass -File .\synthesize_windows.ps1 -InputFile .\script.txt -OutputFile .\podcast.wav -Voice "Microsoft Zira Desktop"
        ```
        Outputs WAV (Windows has no built-in mp3 encoder). If they want mp3, they'll need
        `ffmpeg` installed, then: `ffmpeg -i podcast.wav -codec:a libmp3lame -qscale:a 2 podcast.mp3`.
        If voice selection fails, point them to the voice-listing snippet in the script's
        header comment.

4. **Optional: mix in background music**
   ```bash
   chmod +x scripts/mix_background.sh
   scripts/mix_background.sh /home/claude/podcast.mp3 /path/to/music.mp3 /home/claude/podcast_final.mp3 -18dB
   ```
   Music loops under the narration and is trimmed to the narration's length. Lower `-18dB`
   (e.g. `-24dB`) if the music overpowers the voice.

5. **Deliver the file**
   Copy the final MP3 to `/mnt/user-data/outputs/` and use `present_files` to share it.

## Notes

- If a user uploads a PDF, extract text from the actual uploaded file at
  `/mnt/user-data/uploads/...` — don't fabricate content.
- Keep narration reasonably thorough by default (see the length guidance in step 2) — a
  300-word blurb from a 20-page paper loses too much. Only trim aggressively if the user asks
  for something short or quick.
- If the user explicitly wants higher-quality voices and has (or is willing to provide) an API
  key for a TTS provider, that's a different workflow — ask before assuming espeak-ng is good
  enough for their use case.
