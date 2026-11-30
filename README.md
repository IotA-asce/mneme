# Mneme

**A local cognition prototype for a lifelike android head.** Mneme turns observations into attention and intent, retrieves context from memory, and expresses its responses through a browser avatar and simulated skills. The Local Living Lab runs on your computer. Physical actuation is a future stage.

[Try the browser lab](#try-the-browser-lab) · [Current status](#current-status) · [Memory and runtime](#what-works-now) · [Architecture docs](docs/README.md)

![Mneme Local Living Lab showing the virtual head recalling a preference, alongside cognition and memory review panels](docs/assets/living-lab.png)

*The Local Living Lab with fake devices and a synthetic conversation. The avatar’s response comes from Mneme’s deterministic memory and dialogue loop.*

## Try the browser lab

From a clone of this repository, use Python 3.11 or later.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e .
mneme ui --device-backend fake
```

Open `http://127.0.0.1:8765`. Send “Remember that I like tea” and then “What do I like?” to see memory recall and inspect the runtime state. The fake-device demo runs with the base install. The [Local Living Lab runbook](docs/runbooks/LOCAL_LIVING_LAB.md) covers optional speech, vision, and model setup.

## Current Status

As of 2026-06-13, Stages 0-5 of the master roadmap are complete and Stage 6 has its foundation implemented:

- **Stage 0:** V1 memory core.
- **Stage 1:** autonomous memory lifecycle.
- **Stage 2:** bench cognition integration.
- **Stage 3:** cross-platform runtime and terminal virtual head.
- **Stage 4:** real device discovery and live-perception worker contracts.
- **Stage 5:** conversational presence with virtual speech, avatar state, virtual skills, and interruption handling.
- **Stage 6:** Local Living Lab foundation with optional native local speech, model registry, Ollama local-cognition health checks, native camera/person-presence backends, a local browser UI, and evaluation logs.

Physical embodiment is now deferred behind the Local Living Lab. ROS, GPIO, serial, PWM, servo control, microcontroller flashing, and physical actuator work are not part of the current runtime.

See `docs/architecture/MASTER_ROADMAP.md` and `docs/status/REPO_STATUS.md` for the detailed status record, and `docs/README.md` for a full map of the documentation.

## What Works Now

### Memory Core

- SQLite storage with tracked, checksummed migrations.
- Dataclass domain models for candidates, salience, episodes, facts, queries, and bundles.
- Configurable salience scoring with explanations and explicit-remember override.
- Raw traces, episodes, facts, summaries, meta-memory, and working-context snapshots.
- Provenance chains across raw traces, episodes, facts, and summaries.
- Speakability filtering for memories that should not be spoken.
- Conflict-aware semantic facts: confirmed facts outrank inferred facts, and contradictions are not silently overwritten.
- Deterministic retrieval over facts, episodes, and summaries with ranking explanations.
- Decay/downranking, suppression, and explicit purge workflows.
- Deterministic consolidation summaries for repeated episodes.

### Runtime Cognition

- Local ROS-like event model and deterministic in-process event bus.
- Bounded sensory echo and explicit working memory.
- Scenario replay from YAML/JSON fixtures.
- Shared world model for persons, active speaker, sound, touch, internal state, and safety level.
- Attention manager with dwell/lock, habituation, inhibition-of-return, curiosity scanning, and ranking explanations.
- Executive intent generation with safety priority, goal stack, response timing, memory-informed responses, and deterministic idle rotation.
- Deterministic dialogue planner with provenance-aware phrasing and speakability filtering.
- Self model and versioned procedural-memory parameters.

### Virtual Head Runtime

- `mneme run` starts a one-process terminal virtual head.
- Typed input becomes `speech_transcript` perception events.
- Scripted JSON mode supports deterministic demos and replay/debug use.
- Fake camera, microphone, and speaker inventory is the default for tests and CI.
- Real OS-backed device inventory can list host cameras, microphones, and speakers.

### Conversational Presence

Stage 5 adds a virtual presence layer on top of the runtime:

- Dialogue plans become virtual `speech` skill goals.
- The default speech backend is simulated and records output in JSON without playing audio.
- Optional local TTS command adapters can play speech through tools installed on the host.
- Speech voice selection can be passed with `--voice` and is persisted as procedural memory.
- A virtual avatar state tracks listening, thinking, speaking, gaze target, idle blink pattern, and safety mode.
- Barge-in is handled deterministically: user speech while Mneme is speaking preempts the active speech skill.
- Virtual skills publish accepted/running/completed/preempted/canceled status events using the same event contracts future physical skills will use.

### Local Living Lab

Stage 6 starts the brain-first local loop:

- Optional local extras are declared for microphone/speaker streaming, WebRTC VAD, faster-whisper ASR, Kokoro TTS, OpenCV camera capture, and MediaPipe face detection.
- Native local backends sit behind the existing worker/output contracts, so `speech_transcript`, virtual `speech` goals, skill statuses, memory, attention, executive, and dialogue flow stay unchanged.
- `config/models.yaml` tracks local model metadata; model files live under `.local/models/` and are never committed.
- `mneme models list`, `mneme models verify`, and guarded `mneme models download` support local model hygiene.
- `mneme cognition check` verifies the local Ollama service, checks whether `qwen2.5:1.5b` is installed, and can run one bounded non-streaming probe.
- `mneme run --profile local-cognition` can use the checked Ollama model as a bounded wording layer after deterministic memory retrieval and dialogue planning.
- `mneme run --profile local-speech` opts into native microphone/ASR/TTS backends when optional packages and local models are available.
- Live speech diagnostics track ASR/no-speech/error outcomes, response generation, TTS status, barge-ins, duplicate suppressions, latency fields, and stuck-state signals in runtime JSON.
- `mneme run --profile local-vision` opts into OpenCV camera capture and optional MediaPipe face/person observations.
- `mneme ui` serves a lightweight browser UI that visualizes avatar/runtime state, accepts typed input, refreshes the local device inventory, and saves preferred camera/microphone/speaker selections.
- `--evaluation-log` and `mneme eval summarize` record local daily-driver metrics for later brain-loop evaluation, including speech-loop counters when present.
- `mneme eval speech` runs fake-backed live-speech soak fixtures for no-speech handling, ASR failure, TTS failure, barge-in, duplicate-response prevention, and stuck-state detection.
- `mneme eval cognition` runs the bundled deterministic cognitive benchmark suite, and `mneme eval capability` reports conservative capability ladder evidence.
- User turns are classified before dialogue planning, so Mneme can distinguish remembering, recall, correction, forget, confirmation, self/capability/status, and explanation questions.
- “Why did you say that?” can explain the memory refs used by the previous response when the answer was memory-backed.
- `mneme review` lists, explains, applies, and rejects supervised memory review records for corrections, forget requests, confirmations, and contradiction challenges.

### Live Perception

Stage 4 live perception is implemented through repo-owned worker contracts and local command adapters:

- `LiveVisionWorker` selects a discovered camera, captures bounded keyframes through a configured command adapter, stores raw frame traces, and publishes `camera_frame` / `person_seen` events.
- `LiveSpeechWorker` selects a discovered microphone, accepts local transcript output through a configured command adapter, stores transcript traces, and publishes `speech_transcript` events.
- Explicit "remember" phrases in live transcripts can become memory candidates and semantic facts through the existing promotion/extraction pipeline.
- `PerceptionFusionCalibrator` publishes speaker/person match diagnostics with latency and confidence.
- Frame archive retention is bounded by count, age, and total bytes.

The base package intentionally does not install OpenCV, face models, VAD, ASR, or TTS engines by default. Native backends are optional extras and are tested with fakes in CI.

## What Is Not Implemented Yet

- Real local model files are not bundled. You must place or download compatible file-managed models under `.local/models/`, and pull Ollama-managed models with Ollama.
- Local LLM-backed wording is implemented as an opt-in layer. It does not own intent, memory selection, safety, or confirmed memory writes.
- Real-device quality has not been tuned in CI; local mic/camera permissions, model speed, and audio playback must be validated on your machine.
- The browser UI is a lightweight local dashboard, not a polished graphical avatar renderer.
- Long-running process supervision, private-log redaction workflows, person-continuity evaluation, real-device live speech/vision soak sessions, and polished avatar rendering are not implemented yet.
- Physical skill controllers and actuator bridge.
- Physical hardware control, GPIO, serial, PWM, firmware flashing, or ROS runtime nodes.
- Cloud LLM integration.

## Install

Mneme targets Python 3.11.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
python -m pip install -e '.[dev]'
```

Optional Local Living Lab extras:

```bash
# Microphone/speaker streaming
python -m pip install -e '.[audio-local]'

# WebRTC VAD
python -m pip install -e '.[vad-local]'

# faster-whisper ASR
python -m pip install -e '.[asr-local]'

# Kokoro TTS
python -m pip install -e '.[tts-local]'

# OpenCV + MediaPipe vision
python -m pip install -e '.[vision-local]'

# All current local speech/vision extras together
python -m pip install -e '.[local-lab]'
```

Initialize the local SQLite database:

```bash
mneme-memory init-db
```

The default database path is `.local/android_brain_memory.sqlite3`.

## Verify

Run the canonical local check:

```bash
python scripts/dev_check.py
```

This runs:

```bash
python scripts/init_db.py
python scripts/smoke_test_memory.py
python -m pytest
```

The current suite covers memory models, storage, migrations, salience, retrieval, provenance, conflicts, consolidation, decay, runtime events, working memory, scenario replay, world model, attention, executive behavior, dialogue planning, device discovery, live-perception adapters, conversational presence, Local Living Lab fake backends/model registry/UI/evaluation logging, and the virtual-head runtime.

## Run Mneme Brain Locally

Use this path when you want to run the current brain with memory, local cognition, the UI, review tools, speech/vision seams, and evaluation.

1. Install and verify the base brain:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip setuptools wheel
python -m pip install -e '.[dev]'
mneme-memory init-db
python scripts/dev_check.py
```

2. Check the local cognitive model. Ollama-managed models are not stored in git.

```bash
ollama pull qwen2.5:1.5b
mneme cognition check --json
```

3. Run the typed local cognition loop:

```bash
mneme run --profile local-cognition --json --input "hello Mneme"
mneme run --profile local-cognition --json \
  --input "remember that I like green tea" \
  --input "what do I like?" \
  --input "why did you say that?"
```

4. Open the local browser UI:

```bash
mneme ui --cognition-profile local
```

Then open `http://127.0.0.1:8765`. Use **Refresh list** and **Save devices** to select camera, microphone, and speaker. Saved selections go to `.local/runtime_preferences.json` and are reused by future UI and terminal runs.

5. Run local speech after installing optional speech extras and placing ASR/TTS models:

```bash
python -m pip install -e '.[local-speech]'
mneme run \
  --profile local-speech \
  --asr-model .local/models/faster-whisper-base \
  --record-ms 3000 \
  --json
```

For macOS speech output without Kokoro, use the command adapter:

```bash
mneme run --profile local-speech --tts-command "say {text}" --json
```

6. Run local vision after installing optional vision extras:

```bash
python -m pip install -e '.[vision-local]'
mneme run --profile local-vision --face-backend mediapipe --json
```

7. Run combined local-lab mode with explicit local cognition:

```bash
mneme run \
  --profile local-lab \
  --cognition-backend ollama \
  --cognition-model qwen2.5:1.5b \
  --json
```

8. Review supervised memory changes:

```bash
mneme review list --json
mneme review show --review-id review_... --json
mneme review apply --review-id review_... --reason "user approved" --json
mneme review reject --review-id review_... --reason "not correct" --json
mneme review explain --memory-kind fact --memory-id fact_... --json
```

9. Evaluate cognition and speech reliability:

```bash
mneme eval cognition --json
mneme eval capability --json
mneme eval speech --json
mneme run --json --input "hello Mneme" --evaluation-log .local/evaluation/daily_driver.jsonl
mneme eval summarize --path .local/evaluation/daily_driver.jsonl --json
```

Local files to know:

- `.local/android_brain_memory.sqlite3` - default memory database.
- `.local/runtime_preferences.json` - saved camera/mic/speaker choices.
- `.local/models/` - file-managed local models; not committed.
- `.local/evaluation/` - daily-driver JSONL metrics.
- `.local/perception_frames/` and `.local/audio/` - bounded local media artifacts when live profiles are used.

Current limits: no physical hardware control, no required cloud dependency, no autonomous confirmed-memory writes from model output, and CI uses fake devices/models for live speech and vision behavior. Real microphone, camera, ASR, TTS, and speaker quality still need manual validation on your machine.

## Memory CLI

Use the high-level CLI for JSON-oriented memory work:

```bash
mneme-memory inspect-db
mneme-memory retrieve --query-text memory --max-results 3
mneme-memory consolidate-once
```

Primary commands:

- `init-db`
- `remember-candidate`
- `add-episode`
- `add-fact`
- `retrieve`
- `consolidate-once`
- `inspect-db`
- `inspect-provenance`
- `inspect-decay`

The older script entry point remains available:

```bash
python scripts/mneme_memory.py inspect-db
```

See `docs/runbooks/MEMORY_CLI.md` for payload examples.

## Virtual Head

Run a typed terminal interaction:

```bash
mneme run --input "hello Mneme"
mneme run --json --input "remember that I like tea" --input "what do I like"
```

Plain interactive mode waits for keyboard input and prints a response after each line:

```bash
mneme run
# type: hello Mneme
# type: /quit
```

Use live ticking when you want Mneme to keep polling configured perception workers instead of waiting on the keyboard:

```bash
mneme run --live
mneme run --live --live-ticks 5 --json
```

Plain `mneme run` does not open the microphone or camera. Use `--live` with `--profile local-speech`, `--profile local-vision`, or `--profile local-lab` after optional dependencies and model files are configured.

Live mode prints human-readable status as it runs:

```text
vision: frame from Brio 100; person detection is off (add --face-backend mediapipe)
vision: frame from Brio 100; face detection unavailable: ValueError:MediaPipe task face detection requires a local model asset (run `mneme models verify mediapipe_face_detector --json`)
speech: ASR/capture failed: capture_error:HFValidationError (check --asr-model path; run `mneme models verify --profile local-speech --json`)
attention: curiosity:scan_center (curiosity_idle)
presence: idle; gaze=curiosity:scan_center
```

When `--json` is used, these live status lines go to stderr and the final JSON dump stays on stdout. Use `--quiet-live-status` to suppress the human-readable stream.

Run with simulated speech output visible in JSON:

```bash
mneme run --json --virtual-speech-duration-ms 500 --input "hello Mneme"
```

Use a local TTS command adapter. The base package does not install a TTS engine; the command must already exist on your machine.

```bash
mneme run --tts-command "say {text}" --voice Samantha --input "hello Mneme"
```

Command placeholders:

- `{text}`: utterance text from the dialogue planner,
- `{voice}`: selected voice label,
- `{device_id}`: optional speaker device ID.

Disable virtual presence if you only want text responses and cognition events:

```bash
mneme run --no-virtual-presence --input "hello Mneme"
```

Use real device inventory:

```bash
mneme run --device-backend real --json --input "hello"
```

Use an empty inventory for no-device tests:

```bash
mneme run --device-backend none --json --input "hello"
```

See `docs/runbooks/VIRTUAL_HEAD.md` and `docs/runbooks/CONVERSATIONAL_PRESENCE.md`.

## Local Living Lab

Inspect local model configuration:

```bash
mneme models list --json
mneme models verify --json
```

Model files belong under `.local/models/`. The default registry documents expected paths, license notes, service-managed models, and profiles, but does not download model files unless a registry entry explicitly includes a `download_url`.

Check the default local cognitive model through Ollama:

```bash
ollama pull qwen2.5:1.5b
mneme cognition check --json
mneme cognition check --no-probe --json
```

Run typed terminal chat with local model wording:

```bash
mneme run --profile local-cognition --json --input "hello Mneme"
mneme run --profile local-cognition --json --input "what do I like?"
```

Run the full local-lab profile with explicit local cognition:

```bash
mneme run \
  --profile local-lab \
  --cognition-backend ollama \
  --cognition-model qwen2.5:1.5b \
  --json
```

Open the UI with local cognition status and model-backed wording:

```bash
mneme ui --cognition-profile local
```

Model wording is bounded by deterministic context construction, schema validation, memory-ref checks, speakability filtering, and deterministic fallback.

Run native local speech when optional packages and models are installed:

```bash
python -m pip install -e '.[local-speech]'
mneme models list --profile local-speech --json
mneme models verify --profile local-speech --json
mneme run --profile local-speech --json
```

Useful local speech flags:

```bash
mneme run \
  --profile local-speech \
  --asr-model .local/models/faster-whisper-base \
  --asr-device cpu \
  --asr-compute-type int8 \
  --live \
  --record-ms 3000 \
  --json
```

Run native local vision when optional packages and a camera are available:

```bash
python -m pip install -e '.[vision-local]'
mneme models verify mediapipe_face_detector --json
mneme run --profile local-vision --face-backend mediapipe --json
```

Without `--face-backend mediapipe`, local vision captures camera frames but does not publish `person_seen` events, so Mneme may only show curiosity/scan attention rather than person tracking.

With current MediaPipe task-based installs, face detection also needs an approved model file at `.local/models/mediapipe/face_detector.task` or a custom path passed with `--face-model-path`.

Open the local browser UI:

```bash
mneme ui
```

Then visit `http://127.0.0.1:8765`. The UI visualizes runtime/avatar state, can submit typed input, and can save preferred camera, microphone, and speaker devices. Use **Refresh list** if the dropdowns only show **Auto** after granting permissions or connecting a device. Saved device selections are stored in `.local/runtime_preferences.json` and are reused by later `mneme ui` and `mneme run` sessions.

Terminal runs can also use explicit one-off device IDs:

```bash
mneme run \
  --profile local-speech \
  --microphone-device-id microphone_abc123 \
  --speaker-device-id speaker_def456 \
  --json
```

Record and summarize local daily-driver metrics:

```bash
mneme run --json --input "hello Mneme" --evaluation-log .local/evaluation/daily_driver.jsonl
mneme eval summarize --path .local/evaluation/daily_driver.jsonl --json
```

Run the local cognitive benchmark suite, speech soak suite, and capability evidence report:

```bash
mneme eval cognition --json
mneme eval speech --json
mneme eval capability --json
```

Try memory-backed explanation:

```bash
mneme run --json \
  --input "remember that I like green tea" \
  --input "what do I like?" \
  --input "why did you say that?"
```

Review and apply supervised memory changes:

```bash
mneme run --json \
  --input "remember that I like green tea" \
  --input "what do I like?" \
  --input "actually I like coffee"

mneme review list --json
mneme review apply --review-id review_... --reason "user approved correction" --json
mneme review explain --memory-kind fact --memory-id fact_... --json
```

See `docs/runbooks/LOCAL_LIVING_LAB.md`, `docs/runbooks/LOCAL_MODELS.md`, `docs/runbooks/LOCAL_COGNITIVE_MODELS.md`, `docs/runbooks/COGNITIVE_BENCHMARKS.md`, and `docs/memory/MEMORY_REVIEW.md`.

## Live Perception Adapters

Camera frame command:

```bash
mneme run \
  --device-backend real \
  --camera-command "your-camera-tool --output {output}" \
  --json
```

Speech transcript command:

```bash
mneme run \
  --device-backend real \
  --speech-command "your-local-asr --device {device_id}" \
  --json
```

Available placeholders include:

- `{output}` for the frame archive path,
- `{device_id}` for the Mneme device ID,
- `{label}` for the OS-reported device label.

See `docs/runbooks/REAL_DEVICE_DISCOVERY.md` and `docs/runbooks/LIVE_PERCEPTION.md`.

## Scenario Replay

Run deterministic perception scenarios:

```bash
python scripts/replay_scenario.py tests/fixtures/basic_conversation.yaml
```

The script prints JSON containing the replay result, sensory echo snapshot, and working-memory snapshot.

See `docs/runbooks/SCENARIO_REPLAY.md`.

## Project Map

- `src/android_brain_memory/` - Python package.
- `storage/migrations/` - SQLite migrations.
- `config/memory.yaml` - salience, retention, privacy, and storage defaults.
- `interfaces/` - ROS-style draft contracts, aligned with Python models.
- `tests/` - unit, integration, storage, runtime, and replay tests.
- `docs/architecture/` - roadmap, status, runtime boundaries, serialization, and ROS plan.
- `docs/memory/` - memory model, storage, retrieval, salience, provenance, conflicts, consolidation, decay, and self model.
- `docs/runbooks/` - local development, CLI, virtual head, conversational presence, device discovery, live perception, local cognitive models, and scenario replay.
- `memory/` - durable project memory for completed features, decisions, investigations, and risks.
- `implement/` - implementation plans and architectural rules for non-trivial changes.

## Safety Notes

- Mneme must remain debuggable and safe.
- Real hardware control is not present in this repository today.
- Perception workers publish observations only; they do not command behavior.
- Nothing should bypass the executive/skill/actuator separation when those layers are added.
- Do not store secrets, private credentials, or API tokens in memory provenance or repository files.

For contributor rules, read `AGENTS.md` before making changes.
