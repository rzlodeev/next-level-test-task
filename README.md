## Project overview

This project is a modified LiveKit agents starter project that adds functionality of passing speech-to-text recognition confidence to LLM, so if it lower than threshold set, agent asks user to repeat himself. Main logic is described in `agent.py`. For scope of this project,
we use Deepgram for STT, OpenAI for LLM and ElevenLabs for TTS.

### Workflow

 Initialized `class Assistant(Agent)` that represents the agent. We extract confidence score
 from the speech events from Deepgram by overwriting its default method `stt_node()`, 
 then construct and append additional message to the LLM chat context by overwriting method `on_user_turn_completed()`. Instructions for LLM on how to react and the confidence threshold are passed from the prompt.

The threshold as well as other settings such as LLM prompt is defined and could be changed in the `src/config.py`. Method `llm_node()` was overwritten for logging purposes only and thus can be removed if needed.

### Notes
 - I would personally prefer approach of programmaticaly splitting agent behaviour based on confidence score instead of passing it to the LLM context since its a numeric, not semantic value (example: https://github.com/livekit/agents/issues/3585). However, task description excplicitly mentioned this method.
 - By manual testing (which I believe should be enough for the scope of this project) I've noticed that threshold confidence score of 0.6 mentioned in the task description is too low: poorly transcripted text starts around 0.8-0.85. However, this needs further investigation that was outside scope of this project.
- Currently end-to-end latency is pretty high even for small conversations (4000-5000ms). I would set that problem high priority for future steps, probably trying to resolve it using realtime models instead of separate STT-LLM-TTS ones.

## Installation

The agent lives in the [`voice-agent/`](voice-agent/) directory and is managed with [`uv`](https://docs.astral.sh/uv/). All commands below are run from inside that directory.

### Prerequisites

- Python 3.10–3.14
- [`uv`](https://docs.astral.sh/uv/getting-started/installation/) installed
- A [LiveKit Cloud](https://cloud.livekit.io/) project (or self-hosted LiveKit server)
- Deepgram API, OpenAI API and ElevenLabs API keys that you can take from the corresponding websites.

### Local setup (uv)

```console
cd voice-agent
uv sync
```

Set `LIVEKIT_URL`, `LIVEKIT_API_KEY`, and `LIVEKIT_API_SECRET` in `.env.local`, or populate them automatically:

```console
lk cloud auth
lk app env --write --destination .env.local
```

Set providers API keys in `.env.local` as well:
```
DEEPGRAM_API_KEY=
OPENAI_API_KEY=
ELEVEN_API_KEY=
```

Run the agent locally:

```console
uv run python src/agent.py dev
```
