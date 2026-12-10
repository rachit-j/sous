# Sous

A browser-based AI cooking assistant with visual progress tracking and conversational voice guidance.

Demo Video: [YouTube](https://youtu.be/qhGJfjo-dT8)

Sous combines structured recipes, periodic camera observations, and spoken assistance to help cooks follow a recipe while keeping their hands free. Users can choose between quiet monitoring and step-by-step guidance, ask questions about the current cooking state, and correct the system when its observations are wrong.

[Open Sous](https://sous.rachitjaiswal.com) · [Quick start](#quick-start) · [Architecture](#architecture) · [Documentation](#documentation)

## Guidance modes

| Mode | Experience |
| --- | --- |
| **Keep an Eye Out** | Follow progress on screen, with spoken interruptions focused on timers and advisory alerts. Ask questions whenever you need help. |
| **Talk Me Through It** | Hear each new step along with conversational guidance as you cook. |

Switch modes during a session, interrupt a spoken response, or pause guidance. **Next**, **Back**, and **Correct Step** keep the cook in control when the camera misses something or Sous gets it wrong.

## Features

- **Visual progress tracking.** Each step includes instructions and a visual completion cue. Periodic camera snapshots help Sous assess progress.
- **Conversational voice.** Ask questions naturally and interrupt responses by speaking. The voice companion can retrieve the current recipe, progress, timers, and recent observations.
- **On-demand camera questions.** Questions such as “What do you see?” can request a fresh camera snapshot through the vision model.
- **Recipe generation.** Describe a dish, available ingredients, equipment, servings, and time. Review the generated draft in the editor before saving.
- **Preparation and timers.** Use ingredient and equipment checklists, a quick timer, and multiple named timers.
- **Personal and shared recipes.** Use bundled recipes, create personal recipes, copy shared recipes, and prepare serving-size drafts. Administrators can manage global recipes.
- **Session history.** Review completed sessions and add private notes.
- **Kitchen view.** A responsive layout keeps the camera, conversation, and cooking controls together, with optional fullscreen and screen wake lock where supported.

The bundled **Desk demo — hand gestures** lets you try visual tracking and automatic step progression without ingredients or a kitchen, using real model inference.

## Quick start

### 1. Start the app

Install Docker with Docker Compose, then run:

```sh
git clone https://github.com/rachit-j/sous.git
cd sous
docker compose up -d --build
```

Open **[http://127.0.0.1:5050](http://127.0.0.1:5050)** and create the first administrator account. Additional accounts are created by an administrator in **Settings**; there is no public signup.

No host Python or Node installation is needed. The default Compose configuration makes Sous accessible from your computer only.

### 2. Connect AWS Bedrock

As an administrator, open **Settings**:

1. Create the shared credential vault with a separate unlock passphrase.
2. Save an AWS access key ID, secret access key, optional session token, and region.
3. Discover and select an image-capable model, or enter a compatible model or inference-profile ID.
4. Save the shared model.

One administrator-managed AWS connection serves everyone on the instance. Other users do not need their own AWS credentials. Sous uses credentials saved in Settings; it does not use ambient AWS environment credentials or `AWS_PROFILE`.

For conversational voice, the selected region and AWS permissions must also support **Amazon Nova 2 Sonic** (`amazon.nova-2-sonic-v1:0`). Voice uses that model independently of the selected vision model. Tiffany and Matthew are available voice choices.

**After every server restart or deployment, an administrator must unlock the vault again.** Manual steps and timers remain usable while the connection is locked.

See [provider setup](docs/providers.md) and [credential settings](docs/settings.md) for details.

### 3. Start a cook

Choose a recipe, review the preparation checklist, and select a guidance mode. Position the camera so it can see the relevant workspace, then enable monitoring. Start the voice companion separately when you want spoken conversation.

Try **Desk demo — hand gestures** first to check your camera, model connection, and automatic progression. For cooking, an overhead or angled view helps show the contents of bowls and pans.

Camera checks run every **10 seconds** by default, adjustable from **1–15 seconds** in Settings. You can also select **Analyze now**.

### Managing the app

```sh
docker compose logs -f sous    # Follow application logs
docker compose stop           # Stop while keeping data
docker compose up -d          # Start again
docker compose up -d --build   # Rebuild after code or recipe changes
```

Accounts, recipes, cooking history, and the encrypted vault persist in a named Docker volume. See [Docker setup](docs/docker.md) for storage and port configuration.

## Architecture

Sous separates model-generated observations and conversation from the application logic that manages cooking progress.

- **Browser interface:** Captures camera snapshots and microphone audio, displays recipe progress and observations, and provides cooking controls. Communicates with the backend over HTTP and WebSockets.
- **Flask backend:** Handles authentication, model requests, cooking sessions, timers, and step transitions. Validates model responses before applying changes.
- **Vision model:** Uses AWS Bedrock to analyze snapshots against the current step's visual completion cue and answer on-demand camera questions.
- **Voice companion:** Uses Amazon Nova 2 Sonic for spoken conversation, with tools to retrieve cooking context and request visual information.
- **SQLite database:** Stores accounts, recipes, cooking sessions, timers, structured observations, and events.

**Visual monitoring.** The browser sends a snapshot with the current recipe context. The backend validates the model's structured observation and decides whether it qualifies toward a step transition. Two consecutive completion observations with model-reported confidence of at least **0.85** are required to advance one step. An obstructed view or advisory safety concern cannot qualify. Confidence is a heuristic, not a calibrated accuracy guarantee.

**Conversational assistance.** The voice companion uses `get_cooking_context` to retrieve current state and `look_at_camera` to request a fresh visual description. These tools are read-only: the conversational agent does not change cooking steps or timers. Recipe creation uses a separate `draft_recipe` tool that fills the editor without saving or starting a cook.

**Human control.** Manual corrections invalidate outdated inference results so a delayed model response cannot overwrite the cook's correction. Reloading or restarting requires an explicit return to monitoring. Finishing the final step always requires user confirmation.

### Stack and source map

| Component | Implementation |
| --- | --- |
| Web app and APIs | Flask, Jinja, plain JavaScript, CSS |
| Persistent state | SQLite |
| Visual analysis and recipe generation | AWS Bedrock Converse |
| Conversational voice | Amazon Nova 2 Sonic over a Flask-Sock WebSocket bridge |
| Runtime | Docker, Gunicorn with one worker and eight threads |
| Production delivery | GitHub Actions, GHCR, Docker Compose, host Nginx |

| Path | Responsibility |
| --- | --- |
| `app.py` | API routes, cooking state, inference validation, and revision checks |
| `providers.py` | Bedrock visual observations and on-demand camera descriptions |
| `voice.py` | Streaming speech, interruption, context tools, and voice recipe drafting |
| `recipe_ai.py` | Structured recipe generation |
| `recipes.py`, `library.py`, `recipes/` | Recipe validation, personal/global libraries, and bundled recipe data |
| `cooking.py` | Timers, preparation checklists, history, notes, and advisory alerts |
| `accounts.py`, `settings.py` | Accounts, preferences, and the shared encrypted AWS vault |
| `templates/`, `static/` | Browser interface, media capture, and kitchen layout |
| `tests/`, `docs/` | Automated checks and detailed documentation |

## Local development

Use **Python 3.12**. There is no frontend build step.

```sh
python3.12 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
flask --app app run --debug --host 127.0.0.1 --port 5050
```

On Windows, activate with `.venv\Scripts\Activate.ps1` in PowerShell instead.

Configure AWS through the app's Settings page, as in the Docker setup. The current application uses Bedrock as its only model provider; older references to Ollama or other adapters describe previous versions.

### Verification

From the activated virtual environment:

```sh
python -m unittest discover -s tests -v
node --check static/app.js
node --check static/v2.js
node --check static/kitchen.js
node --check static/voice.js
node --check static/voice-worklet.js
```

Node is needed for these JavaScript syntax checks, not to run Sous.

To include the synthetic localhost WebSocket tests:

```sh
SOUS_VOICE_SOCKET_TESTS=1 python -m unittest tests.test_voice_socket -v
```

Browser tests use an isolated WebKit installation under `/tmp` with synthetic media and mocked model responses:

```sh
PLAYWRIGHT_BROWSERS_PATH=/tmp/sous-webkit python -m playwright install webkit
TMPDIR=/tmp SOUS_BROWSER_TESTS=1 PLAYWRIGHT_BROWSERS_PATH=/tmp/sous-webkit \
  python -m unittest tests.test_browser tests.test_browser_settings \
  tests.test_browser_voice tests.test_browser_v2 tests.test_browser_v2_accounts -v
```

Automated checks do not establish real cooking accuracy or speech quality. See [validation evidence](docs/validation.md) for the scope of recorded checks and optional integration tests.

## Hosting

For a remote instance, use HTTPS with the production Compose override and a configured reverse proxy. Camera and microphone access require a secure browser context, such as localhost or HTTPS.

The repository includes a server setup script, Nginx example, and CI workflow. CI validates the app and runtime image; successful `main` runs publish the tested image to GHCR. SSH deployment is enabled separately through repository configuration.

Keep Gunicorn at **one worker**: unlocked credentials, analysis locks, and voice limits are process-local. Follow the [deployment guide](docs/deployment.md) for server setup, trusted hosts, HTTPS, deployment configuration, and rollback.

## Privacy and limitations

- **Media:** Sous does not persist raw camera frames, microphone audio, or conversational transcripts. Camera snapshots and active voice audio are sent to AWS for inference. Structured observations and cooking events are retained.
- **Credentials:** The shared AWS connection is encrypted at rest using the vault passphrase. The unlock key stays in server memory; the vault locks after a restart.
- **Usage:** Camera checks, recipe generation, and voice are billed to the shared AWS account. Shorter snapshot intervals increase inference usage.
- **Voice capacity:** One voice stream can run across the instance at a time, including recipe creation. Streams stop after seven minutes and require an explicit restart.
- **Visibility:** Monitoring uses intermittent still images. Camera placement, occlusion, and changes between snapshots can cause missed or incorrect transitions.
- **Timers:** Keep Sous open and visible for timely alerts. There is no background notification service; returning to the app detects overdue timers.
- **Scope:** Sous is an experimental cooking assistant. Its visual assessments cannot verify food safety or provide continuous supervision.

## Documentation

| Guide | Covers |
| --- | --- |
| [Docker setup](docs/docker.md) | Running, persistent storage, ports, and container behavior |
| [AWS provider setup](docs/providers.md) | Shared connection, model selection, invocation access, and cost |
| [Accounts](docs/accounts.md) | Administrator setup, ownership, and account recovery |
| [Credential settings](docs/settings.md) | Encrypted vault and preference behavior |
| [Recipes](docs/recipes.md) | Recipe data, completion cues, and bundled examples |
| [Cooking tools](docs/cooking-tools.md) | Timers, preparation, history, and monitoring status |
| [Voice](docs/voice.md) | Conversational audio, camera look, and voice recipe creation |
| [Deployment](docs/deployment.md) | CI/CD, GHCR, Nginx, HTTPS, and rollback |
| [Validation](docs/validation.md) | Recorded verification and remaining limits |

See the [documentation index](docs/README.md) for architecture, API contracts, and earlier design specifications.

## Project

Sous was developed for the Human-AI Interaction course at Carnegie Mellon University by Rachit Jaiswal, Andrea Zhang, Dora Chen, and Varrshitha Kumar.
