# Local TTS

Free, offline text-to-speech for Windows, macOS and Linux. Pick the way you want to listen.

## Download for Windows, Mac or Linux

- **[Download the offline reader (109 MB)](https://github.com/0xkato/local-tts-plugin/releases/download/v0.3.1-beta.1/Local-TTS.html)** to paste text. Open `Local-TTS.html` in Edge, Chrome or Firefox. Choose **Try a sample** or paste an article, then press **Play**. Keep the file to use it again.
- **[Download the browser extension (82 MB ZIP)](https://github.com/0xkato/local-tts-plugin/releases/download/v0.3.1-beta.1/local-tts-0.3.1-chromium.zip)** to listen directly on webpages in Edge or Chrome. Extract the ZIP and open **Start Here.html**. See the [installation steps and Firefox preview](https://github.com/0xkato/local-tts-plugin#read-on-webpages).

Both [portable beta downloads](https://github.com/0xkato/local-tts-plugin/releases/tag/v0.3.1-beta.1) include the same eight English Kokoro voices. Either one works on its own, without an account, Python or a helper app. The reader only saves your text and position if you turn on **Remember**.

## Native desktop app for macOS

The rest of this page covers the Python app in this repository. It includes additional engines, a desktop window and automatic saving of your last article and position.

### Set up from source

```bash
git clone https://github.com/0xkato/local-tts.git
cd local-tts
brew install espeak-ng ffmpeg        # Kokoro needs espeak-ng; speed control needs ffmpeg

# The app itself (any Python 3.10+ with Tk)
uv venv && uv pip install -e .

# The voices, in an environment of their own (Python 3.11+)
uv venv -p 3.11 ~/.local/share/local-tts/voices-env
VIRTUAL_ENV=~/.local/share/local-tts/voices-env uv pip install ".[voices]"

.venv/bin/local-tts
```

`local-tts --check` lists anything that is still missing. `python tts_unified.py`
starts the app too.

### Native voices

Pick one from the engine dropdown, with a voice picker beside it:

| Engine | Voices | Download | Runs on |
|---|---|---|---|
| Kokoro *(default)* | Heart, Bella, Nicole, Michael, Emma, ... | 330 MB | Apple Silicon Mac |
| Phonon | Everly, Hugh, Spencer, Hadley, ... | 220 MB | any laptop |
| Ming 3.0 | James, Emma, Stella, George, Charlotte | 3 GB | recent Apple Silicon Mac |

Kokoro with the Heart voice is the default; where Kokoro cannot run (not an
Apple Silicon Mac, or no espeak-ng) the app opens on Phonon instead. A model
downloads the first time you select it, and only one is in memory at a time.

The voices run in a worker process using that second environment, so the
app's own Python stays light. The app finds the environment on its own; set
`LOCAL_TTS_VOICES_PYTHON` to use one somewhere else. Worker output goes to
`~/.local/share/local-tts/voices-worker.log`.

### Desktop features

- **Sentence-by-sentence playback** -- text is split into sentences, played one at a time with the current sentence highlighted
- **Switch voices mid-article** -- change engine or voice and it carries on from the same sentence in the new voice
- **Keyboard control** -- space to play/pause, arrows to skip, up/down for speed, escape to stop
- **Click to jump** -- click any sentence in the text to start reading from there
- **Pause and resume** -- stop mid-article, come back later, pick up right where you left off
- **Remembers your article** -- reopen the app and your text is still there, resumed where you stopped
- **Progress tracking** -- percentage plus an estimate of the time left
- **Speed control** -- defaults to 1.5x, adjustable from 0.5x to 2.0x. Kokoro changes speed natively; the other voices are re-timed with ffmpeg, which keeps the pitch (without ffmpeg the slider is disabled for them rather than doing nothing)
- **Reads pasted articles cleanly** -- markdown, links and URLs are stripped rather than spelled out
- **Dark themed UI** -- colored transport buttons, highlighted current sentence

### Desktop requirements

- Python 3.10+ with Tk for the app, Python 3.11+ for the voices
- An Apple Silicon Mac for Kokoro and Ming; Phonon runs anywhere
- espeak-ng (Kokoro) and ffmpeg (speed control)
- Audio output device

## Using the engine from other code

The engine is a package without any window code, so other front ends can
install and import it:

```bash
pip install "local-tts @ git+https://github.com/0xkato/local-tts@v1.1.1"
```

```python
from local_tts.engine import NeuralTTSEngine, PlaybackController, VoiceWorkerClient
from local_tts.voices import voice_catalog
```

`local_tts/app.py` is the desktop window built on it, and
[local-tts-plugin](https://github.com/0xkato/local-tts-plugin) the browser
extension.

## Tests

```bash
python -m pytest tests/
```

UI tests need a working Tk display and skip automatically without one. The
voice worker is tested against a built-in fake voice, so no models are needed.

## License

MIT
