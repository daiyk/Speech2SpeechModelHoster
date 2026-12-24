# Speech2SpeechModelHoster

Run [Hugging Face speech-to-speech](https://github.com/huggingface/speech-to-speech) on an Apple silicon Mac. Reachy Mini and other clients can stream microphone audio over a Realtime WebSocket for spoken replies, or send text over HTTP to hear it in a selected voice.

**[View the illustrated Reachy Mini guide](docs/Reachy-Mini-Speech-Guide.pdf)** · **[Download PDF](https://github.com/daiyk/Speech2SpeechModelHoster/raw/refs/heads/main/docs/Reachy-Mini-Speech-Guide.pdf)** (8 pages, 4.6 MB)

**Latest macOS release** · [v0.4.1](https://github.com/daiyk/Speech2SpeechModelHoster/releases/tag/v0.4.1) (December 17, 2026). The **Voices** menu shows language tags for presets and custom voices. Language filters now match presets by their native language and saved voices by their assigned tag. [Full changelog](CHANGELOG.md)

[Install the Mac app](#macos-app) · [Connect Reachy Mini](#connect-reachy-mini) · [Choose a voice](#create-and-use-voices) · [Terminal setup](#set-up-once-terminal-workflow) · [Troubleshooting](#troubleshooting)

## macOS app

Use an Apple silicon Mac running macOS 14 or later. Plan for 16 GB of unified memory and at least 15 GB of free disk space. The app installs its own Python environment and downloads the models on first launch.

1. Download the file ending in `macOS-arm64.dmg` from the [latest release](https://github.com/daiyk/Speech2SpeechModelHoster/releases/latest).
2. Open the DMG, drag **Speech2SpeechModelHoster.app** into **Applications**, eject the disk image, and open the app from Applications.
3. Stay online while the app shows **Preparing**. Click **Show diagnostics** to check progress. When **Start server** appears, choose the access mode below.

This project distributes an ad-hoc-signed app without Apple notarization. If macOS blocks the first launch because it cannot verify the developer, and you trust the download, choose **System Settings → Privacy & Security → Open Anyway** after the first launch attempt. [Apple’s first-launch instructions](https://support.apple.com/en-us/102445)

Choose **Speech2SpeechModelHoster → Check for Updates…** for an immediate check, or
enable automatic checks when prompted. Updates preserve the downloaded models.
If you previously installed a local development copy, install the GitHub release
once to get the updater.

To build locally, use `./macos/build-dmg.sh` for the disk image,
`./macos/build.sh` for the app, or
`./macos/build-installer.sh` for the installer.
See the [app setup guide](docs/macos-app.md), [release instructions](docs/releases.md),
and [validation record](docs/validation.md).

## Connect Reachy Mini

Choose the mode **while the server is stopped**. What matters is where the Reachy app runs, even if you open its control panel in a browser on a different device.

| Reachy setup | Mac access mode | Realtime URL |
|---|---|---|
| Lite over USB or simulator, with the app running on the host Mac | **This Mac** | `ws://127.0.0.1:8765/v1/realtime` |
| Wireless over Wi-Fi, with the app running on the robot | **Local network** | `ws://<mac-lan-ip>:8765/v1/realtime` |

For Wireless, connect both devices to the same trusted network. If several addresses appear, select the Mac’s IP on that network. On the robot, `127.0.0.1` points back to the robot. The server has no authentication and sends audio over unencrypted connections.

1. On the Mac, click **Start server**, wait for **Server online**, then click **Copy URL**. Keep the host window open.
2. In [Reachy Mini Control](https://pollen-robotics.com/reachy-mini/download/), connect to the robot, wait for **Ready**, and start one app under **Applications**.
3. Open that app’s panel and enter the connection settings below. Save them in each app you use.

| App | Where to enter the address | Save |
|---|---|---|
| Conversation Question Reachy | Under **Speech backend**, choose **Local speech-to-speech server**. Paste the full URL into **Local server URL**. | **Save and reconnect** |
| Reachy Mini Pose Coach | Under **Speech server**, choose **Your own server**. Paste the full URL into **Server URL**. | **Save and reconnect** |
| [Standard Reachy Mini Conversation App](https://github.com/pollen-robotics/reachy_mini_conversation_app) | In **Settings → Connection**, choose **Local** for either robot. Enter only the IP address in **Host/IP** and `8765` in **Port**. | **Save connection** |

**Check playback.** The Mac’s **Clients** list should show one connected app. In either study app, use **Prepare missing lines** and then **Play on robot** beside a ready line. In the standard Conversation App, wait for **Ready** and ask a short question. The Mac’s **Conversation** tab shows completed messages.

**Finish or switch modes.** End the session, stop the Reachy app in Control, then click **Stop server** on the Mac. Closing the host window also stops the server. The default configuration accepts one Realtime conversation at a time.

## Set up once (terminal workflow)

For a source checkout, install [uv](https://docs.astral.sh/uv/getting-started/installation/) on an Apple silicon Mac. Skip this section if you installed the DMG. The project targets macOS. CUDA and Windows setups are untested.

```bash
git clone https://github.com/daiyk/Speech2SpeechModelHoster.git
cd Speech2SpeechModelHoster
./scripts/setup.sh
```

The setup script uses Python 3.12, installs the locked dependencies including the server, and runs `speech-hoster doctor`. Python 3.11 is also supported. Stay online for the **first server start** to download the models.

Launchers keep model/resource caches in this repository's ignored `.cache/` directory unless `HF_HOME`, `TORCH_HOME`, or `NLTK_DATA` is explicitly set. If you move to another Mac, run setup there and download or transfer the required model caches; copying a Python `.venv` between machines is not a reliable installation method.

## Start the server

Choose the launcher according to **where the client runs**:

| Client location | Double-click | Client endpoint |
|---|---|---|
| On the same Mac | `Start Local Server.command` | `ws://127.0.0.1:8765/v1/realtime` |
| On another device on the LAN | `Start LAN Server.command` | `ws://<mac-lan-ip>:8765/v1/realtime` |

Terminal equivalents:

```bash
./scripts/serve.sh
./scripts/serve.sh --lan
```

Wait for model loading and the server startup message before connecting. Keep the terminal open and press **Ctrl+C** to stop the server. Disconnect diagnostic clients before connecting another client.

The LAN launcher listens on `0.0.0.0`. Give clients the Mac’s actual LAN IP from **System Settings → Wi-Fi → Details → TCP/IP**. Use a trusted network and allow the server through the macOS firewall if prompted.

## Speak supplied text directly

With the server running, send a short message to `POST /v1/audio/speech`. Qwen3-TTS speaks the supplied text without a conversation or an LLM call. By default the caller receives a mono 16 kHz PCM16 WAV and controls playback.

```bash
curl --fail --silent --show-error http://127.0.0.1:8765/v1/audio/speech \
  -H 'Content-Type: application/json' \
  -d '{"input":"Welcome. The session is ready to begin."}' \
  -o speech.wav
afplay speech.wav
```

Only `input` is required (1–500 characters, including at least one non-whitespace character). The voice defaults to the server’s selected voice (initially Aiden). To select a preset or a saved voice, set `voice` to its catalogue ID. Existing preset names such as `Vivian` are case-insensitive.

Hugging Face’s HTTP TTS backend (`--tts openai`) can point its `--openai_tts_base_url` to `http://127.0.0.1:8765/v1` and use its standard Qwen settings. The endpoint accepts the original `Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice` model ID and the local `qwen3-tts` alias. With `response_format="pcm"`, it returns raw **24 kHz mono signed 16-bit little-endian PCM**. Streaming requires `stream=true`, PCM output, and the default speed of `1`. The adapter’s `stream_format="audio"` is supported.

The macOS app and terminal server expose this route on the same host and port as Realtime. Both load the full pipeline at startup. Direct requests can be made while a Realtime client is connected. Each request chooses its own voice. For a client on another device, replace `127.0.0.1` with the Mac’s LAN IP.

## Create and use voices

Start the server in the Mac app and open **Voices**. Choose a preset, enter a sentence, and click **Play preview** to listen on the Mac. To hear that voice on Reachy, select it in the connected app. In the study apps, use **Reload voices** after adding a voice, then **Save and reconnect** and prepare the missing lines for that voice.

- **Clone voice** accepts up to 30 seconds of M4A (including Voice Memos), WAV, AIFF, FLAC, or MP3 audio. Name the voice and check the words in the transcript. With the default Parakeet profile, the app transcribes the recording for you.
- **Design voice** takes a description and a reference sentence. Generate and replay takes until you find one you like. **Save voice** keeps that take and its transcript. When speaking new text, the Base model uses the saved reference. Delivery can vary slightly between utterances.
- **Language tag** sets which language filter finds a cloned or designed voice. Choose it when creating the voice, or select a saved voice in **Voices** and change the tag there. Changes save automatically. Older voices and untagged imports start with English (`en`). Changing the tag preserves the recording, transcript, ID, and server default. Voice exports include the tag, and reimporting the same voice preserves local tag edits.
- **Play voice preview** lets you hear a cloned or designed voice before saving it. **Export audio** saves a library voice’s preview as a WAV. **Export voice** saves a portable `.s2svoice` file for a custom voice, including the reference audio, transcript, language tag, name, type, and model details. **Import** restores the voice with the same ID on another Mac running this server. Importing the same package again is safe.
- **Use as server default** selects the voice for clients that omit a voice. Clients that specify a voice take precedence. Saved voices and the default persist across restarts in `~/Library/Application Support/Speech2SpeechModelHoster/voices` (or under `SPEECH_HOSTER_HOME`).

The first design downloads the pinned Qwen3-TTS 1.7B VoiceDesign model. Previewing or speaking a cloned or designed voice downloads the 1.7B Base model. Both are 6-bit MLX models, cached locally. Voice design and cloning share one additional model slot in memory.

### Client discovery and selection

`GET /v1/audio/voices` returns `types`, `default_voice`, and a `voices` array. Each entry has an `id`, display `name`, and `type` of `preset`, `cloned`, or `designed`. Use the returned ID even when two voices share a name.

To find English voices, request `?language=en`. This returns Aiden, Ryan, and any saved voices tagged `en`. Presets use [Qwen’s native speaker languages](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice#custom-voice-generate). Cloned and designed voices use their saved tags. Omit the filter or use `?language=auto` to see the full library.

| Language filter | Matching presets |
|---|---|
| English (`en`) | Aiden, Ryan |
| Chinese (`zh`) | Vivian, Serena, Uncle_Fu, Dylan, Eric |
| Japanese (`ja`) | Ono_Anna |
| Korean (`ko`) | Sohee |

Each tagged voice reports its code in `language` and as the only entry in `languages`. The catalog's `voice_languages` lists all available tag choices. If the configured default is outside the filter, `default_voice` is null in that response. The tag only affects discovery. Clients can still request another synthesis language by voice ID.

```bash
curl 'http://127.0.0.1:8765/v1/audio/voices?language=en'
```

For direct speech, send the ID in the `voice` field of `POST /v1/audio/speech`. For Realtime, send a `session.update` before requesting speech, replacing `<voice-id>` with an ID from the catalogue.

```json
{"type":"session.update","session":{"type":"realtime","audio":{"output":{"voice":"<voice-id>"}}}}
```

Omit `audio.output.voice` to use the server default. An explicit preset such as `Aiden` overrides it. In Realtime, `audio.input.transcription.language` is a separate session hint. The bundled Parakeet profile accepts `en` and other codes supported by both recognition and synthesis. Parakeet still detects the spoken language automatically. The hint guides reply generation and speech synthesis.

The bundled CLI also accepts `speech-hoster talk --voice <voice-id>` and `speech-hoster check --voice <voice-id> --speak "Say hello"`. Clients on the LAN can list voices and speak with them. Creating, importing, and exporting voice references is available on the host Mac.

## Connect a Hugging Face client

The original microphone client can connect directly to the running server:

```sh
.venv/bin/speech-to-speech talk --url ws://127.0.0.1:8765/v1/realtime
```

For an SDK integration, point the HTTP base at `http://<host>:8765/v1` and the WebSocket base at `ws://<host>:8765/v1`, then connect with `model="local"`. The SDK accepts a placeholder API key for this local endpoint. See the [client environment example](client.env.example). A client may omit the voice and audio format just as the upstream client does. The upstream default is 16 kHz mono PCM for Realtime audio. [Hugging Face Realtime example](https://github.com/huggingface/speech-to-speech#realtime-api)

## Check the installation and connection

From this repository:

```bash
.venv/bin/speech-hoster doctor
.venv/bin/speech-hoster check --url ws://127.0.0.1:8765/v1/realtime
```

Run the connection check while the server is running with a free conversation slot. A successful handshake confirms that the server accepts the upstream session request.

To exercise language generation and speech synthesis without a microphone:

```bash
.venv/bin/speech-hoster check \
  --url ws://127.0.0.1:8765/v1/realtime \
  --speak "Say hello in one short sentence." \
  --wav /tmp/speech-hoster-test.wav \
  --timeout 120
```

The optional WAV contains the returned mono, 16 kHz PCM16 audio. Choose a new output filename for each run; existing recordings are not overwritten. This check reports time to first received audio after a text request. It does **not** include speech recognition, voice activity detection, or client playback delay.

You can also connect the upstream microphone/speaker client from the Mac:

```bash
.venv/bin/speech-hoster talk
```

Use headphones for this check. macOS may request microphone permission. Quit this client before connecting another client.

Optional full pipeline check, with the server running and a free conversation slot:

```bash
.venv/bin/python scripts/validate_pipeline.py --timeout 180
```

This generates a temporary spoken sample, streams it through recognition and response generation, and completes a function call with a simulated client result using the OpenAI SDK. It prints a JSON report without transcripts. Use `--url` to test another endpoint.

## Models and configuration

The macOS app and terminal launcher both use `speech-to-speech==1.1.0` for audio streaming, interruptions, conversation state, and tool calls. The default pipeline runs on the Mac.

```text
Silero VAD → Parakeet TDT → Qwen3.5-4B (MLX, 4-bit) → Qwen3-TTS (6-bit)
```

The desktop app downloads [pinned model revisions](docs/macos-app.md#model-lock) and uses the Parakeet profile. The terminal launcher uses model IDs from [`mac.yaml`](src/speech_hoster/profiles/mac.yaml) by default. Those IDs do not pin a snapshot revision.

For a custom terminal configuration, copy the profile and run `./scripts/serve.sh --config /path/to/profile.yaml`. Keep the `SPEECH_HOSTER_HOST` and `SPEECH_HOSTER_PORT` environment references in `runtime.server` so `--lan`, `--host`, and `--port` work. Conflicting literal listener settings are rejected. See the [upstream YAML guide](https://github.com/huggingface/speech-to-speech/blob/main/docs/configuration.md) for stage settings.

Language coverage depends on both recognition and synthesis. In particular, the default Parakeet recognizer covers European languages. The alternative [`mac-qwen-asr.yaml`](src/speech_hoster/profiles/mac-qwen-asr.yaml) profile uses Qwen3-ASR for broader language coverage, including CJK; validate recognition quality and latency for the selected language before use:

```bash
./scripts/serve.sh --config src/speech_hoster/profiles/mac-qwen-asr.yaml
```

The default profile is intended for speech conversation. Camera reasoning and additional tool integrations need their own validation and may require another model/backend.

After all resources have been downloaded and a complete conversation has succeeded, test an offline restart:

```bash
./scripts/serve.sh --offline
```

Keep Wi-Fi enabled if a client connects over the LAN. Offline mode disables Hugging Face Hub requests; any separately enabled internet tools still require their own connections.

## Verification

- **Automated checks (December 24, 2026)** — All 77 Python tests and the [Swift model checks](tests/macos_model.swift) passed on the v0.4.1 app code. These cover voice filtering and persistence, speech request handling, Realtime sessions, and Mac client tracking.
- **Real models on one Mac** — The [validation record](docs/validation.md) covers loopback Realtime audio, tool calls, and HTTP speech with the upstream client.
- **Physical Reachy Mini** — The guide uses simulator screenshots and example settings. Verify LAN access, microphone echo, interruptions, playback, and sustained use on your own hardware.

## Before an experiment

Use the [experiment checklist](docs/experiment-checklist.md) on the intended server and client devices. Measure end-of-speech to audible reply, including slow turns and interruptions. Protocol compatibility alone is not an experimental readiness result.

## Troubleshooting

| Symptom | Check |
|---|---|
| Connection refused | Start the server, wait for models to load, and check the address and port. |
| Works on the Mac but not from Wireless | Choose **Local network** or run `./scripts/serve.sh --lan`. Refresh the Mac’s IP, save the updated address in the Reachy app, and check the firewall and Wi-Fi client isolation. |
| The study app opens but cannot reach the speech server | The web panel uses the robot’s address on Wireless or the Mac’s on Lite. Its port is `8042` for Conversation Question Reachy or `7860` for Pose Coach. The speech URL always points to the Mac on port `8765`. |
| Connection closes or reports no available pipeline | Stop other clients. The default profile has one conversation slot. |
| First start appears slow | Open **Diagnostics** or read the terminal output for download and loading progress. Later starts reuse cached models. |
| Offline startup fails | Complete an online startup and conversation first so all selected model resources are cached. |
| Recognition misses speech or playback triggers interruptions | Check the selected language, background noise, speaker volume, and the client’s turn-detection settings. |

The server runs in the foreground so its diagnostics remain visible. Do not change model versions or configuration during a study without recording and retesting the change.
