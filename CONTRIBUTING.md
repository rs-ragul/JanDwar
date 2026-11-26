# Contributing to JanDwar

JanDwar helps people explore NSQF-aligned training and nearby centres under the PM-AJAY livelihood and skilling use case. See the [README](README.md) for the project overview, the [code of conduct](CODE_OF_CONDUCT.md) for participation expectations, and the [security policy](SECURITY.md) for private reports.

## Find the right component

| Area | Where to start |
| --- | --- |
| Android screens, navigation, and state | `MainActivity.kt` and `ui/` under `app/src/main/java/in/jandwar/app/` |
| Multilingual interview and speech | `ai/` for prompts, slot extraction, keyboard fallback, and Android recognition and synthesis |
| Recommendations and catalogue | `data/repository/AppRepository.kt` for ranking and explanations, and `app/src/main/assets/` for runtime data |
| Reference server and browser console | `server/app/core/`, `server/app/channels/`, `server/app/adapters/`, and `server/app/static/` |

## Set up and verify

Use JDK 17 and Android SDK 35. From the repository root, run `./gradlew :app:assembleDebug` or `gradlew.bat :app:assembleDebug` on Windows. For Android UI or speech changes, test the affected flow on a device and record its Android version, language, input mode, and connectivity. [TEST_SCRIPTS.md](TEST_SCRIPTS.md) provides sample profiles.

For server work, use Python 3.12 and a virtual environment. From `server/`, run `python -m pip install -r requirements.txt` and then `python -m uvicorn app.main:app --reload`. The browser console is at `http://127.0.0.1:8000/` and the health endpoint is at `/api/health`. See [server setup](server/DEPLOY.md) for provider configuration.

Run the relevant checks from the repository root.

```text
python tools/audit.py
python tools/check_nlu.py
python tools/check_answers.py
python tools/check_telephony.py
```

## Prepare a pull request

1. Start from `main`, keep the change focused, and describe the user-facing behavior it affects.
2. For shared interview or matching changes, check the corresponding Android and Python paths. Update generated data using the scripts under `work/` and `tools/`. The lexicon and translation generators currently use hard-coded output paths. Point them at your checkout before running them. Run `python tools/extract_flow.py` when changing mirrored interview prompts.
3. For catalogue corrections, include the authoritative source, retrieval date, and confidence or verification status where applicable. Identify the affected role by qualification pack code or the centre by name, district, and state.
4. Open a pull request with checks run and their results. Use synthetic data in examples and redact personal information, provider credentials, and webhook secrets.
