# cltl-custom-llm

A Leolani component that lets a large language model (LLM) act as the
conversational agent in a running Leolani deployment. It listens on the event
bus for user utterances, asks an LLM for a reply, and publishes that reply as
the agent's utterance. Objects reported by an object recognition component
are given to the LLM as what the agent currently sees, and when the user asks
what the agent sees ("What's in front of you?") it answers with a description
of the recognised objects.

The LLM is not run inside this component. It is served by
[`llama-server`](https://github.com/ggml-org/llama.cpp) (llama.cpp) and called
through its OpenAI-compatible API, so any model that `llama-server` can load
can be used.

The component attaches to a Leolani deployment through the message bus, as one
tenant. Nothing in the platform needs to know it exists.

## How it fits together

```
        ┌──────────────────────────┐
        │  rest of the deployment  │
        │  (chat UI, ASR, object   │
        │   recognition, ...)      │
        └───┬──────────┬───────▲───┘
            │          │       │
  cltl.topic.text_in   │   cltl.topic.text_out
   (user utterance)    │    (agent reply)
            │   cltl.topic.object_recognition
            │     (recognised objects)
            ▼          ▼       │
 ┌─────────────────────────────┴─────┐        ┌──────────────┐
 │ LLMService                        │        │ llama-server │
 │   look request? ──────────────────┼──────► │ /v1/chat/... │
 │     yes: describe_objects()       │        │              │
 │     no:  LLMImpl.respond(text) ───┼──────► │              │
 └───────────────────────────────────┘        └──────────────┘
```

The code lives in `src/cltl/llm/`:

| File           | Role                                                                                   |
|----------------|----------------------------------------------------------------------------------------|
| `api.py`       | `LLM` interface: `respond(statement, history, observations)` and `is_look_request(statement)`. |
| `llama_cpp.py` | `LLMImpl`: implementation that calls `llama-server` via the `openai` client.          |
| `describe_objects.py` | `extract_objects()` reads the objects from an `ObjectRecognitionEvent`; `describe_objects()` turns them into a sentence such as "This looks like an office. I see a man and a window." |
| `service.py`   | `LLMService`: subscribes to the input topics, decides how to answer, publishes the reply. |
| `container.py` | Dependency-injection container that creates the LLM and the service and starts them.  |
| `../main.py`   | Entry point: loads the configuration, starts the container and a `/health` endpoint.  |

## Input

The service subscribes to two topics (names are configurable, see
[Configuration](#configuration)):

| Config key     | Default topic                     | Expected payload                                                              |
|----------------|-----------------------------------|-------------------------------------------------------------------------------|
| `topic_in`     | `cltl.topic.text_in`              | `TextSignalEvent`; `payload.signal.text` is the user utterance to respond to. |
| `topic_object` | `cltl.topic.object_recognition`   | `ObjectRecognitionEvent` from `cltl-custom-object-recognition` or `cltl-custom-vlm-object-recognition` (optional). |

### Object recognition results

Each event on `topic_object` replaces what the agent sees in that scenario.
Nothing is published and the LLM is not called. Two things are stored:

- the **labels** of the recognised objects (e.g. `office`, `man`, `window`),
  which are added to the LLM's system prompt as
  `You currently see: office, man, window.`;
- a **description** made by `describe_objects()`, e.g.
  `This looks like an office. I see a man, a window and glasses.` It contains
  the scene (`scene` type), the scene description (`scene_description` type)
  and the detected objects, counted. An image without objects gives no
  description.

Only annotations of type `python-type:cltl.object_recognition.api.Object` or
`python-type:cltl.vlm_object_recognition.api.Object` are read (see
`OBJECT_TYPES` in `describe_objects.py`). Leave `topic_object` empty to turn
vision off.

### User utterances

Each utterance on `topic_in` gets exactly one reply. The service first checks
whether the user asks what the agent sees (`_is_look_request` in `service.py`):

1. The utterance is lowercased and its punctuation removed. If it then equals
   one of the phrases in `LOOK` (e.g. "what do you see", "look"), it is a look
   request, without calling the LLM.
2. Otherwise, if there is no description for the scenario yet, it is not a
   look request (the normal reply is just as good and saves an LLM call).
3. Otherwise the LLM decides with `LLMImpl.is_look_request()`: a separate
   short prompt that answers YES or NO. "What's in front of you?" and
   "Can you describe the room?" are look requests, "I look forward to it" and
   "Look it up for me" are not.

A **look request** is answered with the stored description, or with
"I don't see anything at the moment." if there is none.

**Anything else** is sent to the LLM with a system prompt (built-in base prompt
+ `instruction` + the objects currently seen) and the last 12 messages (6
turns) of the conversation in that scenario. The reply is limited to
`max_tokens`.

So while a description exists, an utterance that is not one of the `LOOK`
phrases costs two LLM calls: the YES/NO check and the reply.

Conversation history, labels and descriptions are kept per scenario id, in
memory; they are lost when the component restarts.

## Output

| Config key  | Default topic         | Payload                                                         |
|-------------|-----------------------|-----------------------------------------------------------------|
| `topic_out` | `cltl.topic.text_out` | `TextSignalEvent` with the LLM reply or the object description, annotated as spoken by the agent. |

The reply carries the scenario id of the utterance it answers, so it ends up in
the same scenario (and tenant). If the LLM returns an empty reply, nothing is
published. The component only speaks when spoken to: object recognition
results alone never produce output.

## Configuration

`config/default.config` holds the standalone defaults; `config/custom.config`
overrides them for a real deployment. The relevant sections:

```ini
[cltl.event]
implementation: kombu             # internal = in-process bus, for local testing

[cltl.event.kombu]
server: $CLTL_AMQP_URL            # broker of the deployment
exchange: cltl.combot
compression: bzip2
tenant: $CLTL_TENANT              # empty = listen to all tenants

[cltl.llm]
model: Qwen/Qwen2.5-7B-Instruct-GGUF:Q4_K_M  # only a label, llama-server serves one model
host: http://localhost:8080       # address of llama-server
temperature: 0.3
# api_key: ...                    # only if llama-server runs with --api-key
max_tokens: 150
topic_in: cltl.topic.text_in      # user utterances to respond to
topic_out: cltl.topic.text_out    # where the agent's replies go
topic_object: cltl.topic.object_recognition   # empty = ignore objects
instruction: You act as an intelligent assistant and you need to help the user with any request.
```

Defaults used when a key is missing (the shipped config files set them all):

| Key           | Default                          | Meaning                                                          |
|---------------|----------------------------------|------------------------------------------------------------------|
| `model`       | `Qwen3VL-8B-Instruct-Q4_K_M`     | Model name sent in the request; `llama-server` ignores it.       |
| `host`        | `http://localhost:9009`          | Base URL of `llama-server` (`/v1` is appended).                  |
| `temperature` | `0.3`                            | Sampling temperature.                                            |
| `max_tokens`  | `150`                            | Maximum length of a reply in tokens.                             |
| `api_key`     | none                             | Only needed if `llama-server` was started with `--api-key`.      |
| `instruction` | none                             | Extra system instruction (e.g. the agent's role), appended to the built-in prompt. |

Each key may appear only once per section; Python's `configparser` rejects
duplicates, so comment out alternatives (as done for `model` in
`config/custom.config`).

`$VAR` values are expanded when read. An unset variable is passed on as the
literal string (with only a warning), so a missing `CLTL_TENANT` makes the
component bind a queue for a tenant literally named `$CLTL_TENANT`.

## Running

Requires Python ≥ 3.11.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 1. Start the LLM backend

The component needs a running `llama-server` (from
[llama.cpp](https://github.com/ggml-org/llama.cpp)) at the `host` in
`[cltl.llm]`. The shipped `config/custom.config` uses the small
`Qwen/Qwen2.5-7B-Instruct-GGUF:Q4_K_M` model (about 4.7 GB, runs on a laptop)
on `http://localhost:8080`.

Install llama.cpp (macOS; for other platforms see the llama.cpp releases):

```bash
brew install llama.cpp
```

Start the server in the background, with its output in `llama-server.log`:

```bash
nohup llama-server -hf Qwen/Qwen2.5-7B-Instruct-GGUF:Q4_K_M \
    --host 127.0.0.1 --port 8080 > llama-server.log 2>&1 &
echo $! > llama-server.pid
```

- `-hf` downloads the model from Hugging Face on the first run and caches it
  (in `~/Library/Caches/llama.cpp` on macOS), so the first start takes a while.
- `nohup` keeps the server running after the terminal is closed.
- The port must match `host` in `[cltl.llm]`.

Wait until the model is loaded; `/health` returns `{"status":"ok"}` once it is
ready (and HTTP 503 while loading):

```bash
until curl -sf http://localhost:8080/health; do sleep 2; done; echo
tail -f llama-server.log          # to follow the server output (Ctrl-C to stop following)
```

Check that it answers:

```bash
curl -s http://localhost:8080/v1/chat/completions -H 'Content-Type: application/json' \
    -d '{"messages":[{"role":"user","content":"Say hello"}],"max_tokens":20}'
```

Stop the server when you are done:

```bash
kill $(cat llama-server.pid) && rm llama-server.pid
```

To use a different model, start `llama-server` with another `-hf` model (e.g.
`unsloth/Qwen3-30B-A3B-Instruct-2507-GGUF:Q8_0` for better answers on a machine
with enough memory) and change `model` in `[cltl.llm]` to the same name;
`model` is only a label, the server always uses the model it was started with.

### 2a. As a tenant in a Leolani deployment

Make sure the deployment's broker is running and reachable (e.g. the
`servers/broker` and `servers/eliza` stacks of a cltl-apps checkout). Then,
with the virtual environment active:

```bash
CLTL_AMQP_URL=amqp://eliza:eliza123@127.0.0.1:5672/ CLTL_TENANT=tenant-a \
    python src/main.py
```

- `CLTL_AMQP_URL` is the broker of the deployment, as seen from outside its
  Docker network.
- `CLTL_TENANT` is the tenant this component serves. It then only receives
  events of `tenant-a`, and its replies only reach that tenant. Left empty, it
  would respond to every tenant on the exchange.

Both are read from `config/custom.config`, which sets
`[cltl.event] implementation: kombu`. `main.py` serves a `/health` endpoint on
port **8012** (`curl http://localhost:8012/health` → `OK`). Opening and closing
scenarios is not its job; that is done by the deployment's own `cltl-context`.

Make sure no other agent (e.g. eliza) answers on the same tenant at the same
time, or the user will get two replies to every utterance. Also run only one
`src/main.py` per tenant, for the same reason. To give the agent vision, also
run `cltl-custom-object-recognition` or `cltl-custom-vlm-object-recognition` on
the same tenant.

After changing the code or the configuration, restart `src/main.py`.

### 2b. Standalone

Without `config/custom.config`, `config/default.config` uses the in-process
event bus (`[cltl.event] implementation: internal`). The component then starts
but receives no events; this is only useful to check that it starts.
