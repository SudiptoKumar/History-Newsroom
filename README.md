<div align="center">

<img src=".github/assets/logo.jpg" alt="Today in History logo" width="112" height="112" />

# Today in History

**Real history, every day, on Telegram.**

Dataset-first history channel: real historical photographs with concise reader-first stories.

[![Live](https://img.shields.io/badge/Live-@HistoryNewsroom-111111?style=for-the-badge&logo=vercel&logoColor=white)](https://t.me/HistoryNewsroom)
[![Telegram%20Newsroom](https://img.shields.io/badge/Telegram%20Newsroom-111111?style=for-the-badge)](#tech-stack)

**[Open Today in History](https://t.me/HistoryNewsroom)**

</div>

## Screenshots

<div align="center">

<img src=".github/assets/screenshot-desktop.png" alt="Today in History desktop screenshot" width="820" />

| Phone |
| :---: |
| <img src=".github/assets/screenshot-phone.png" alt="Today in History phone screenshot" width="300" /> |

</div>

## V1 changes

- Date line is one clean line: `September 21, 1745 🇬🇧 Prestonpans`.
- Event year is no longer duplicated on a second line.
- `People`, `Entity`, and `Category` metadata are removed from posts.
- Cerebras rewrites the title and story into a short historical-news style explainer, targeting a fuller 45–70 word story that explains what happened for a general reader.
- Exa adds web context only when the dataset description is weak or clearly missing context.
- Exactly 3 relevant hashtags are generated. `#TodayInHistory` and date-number hashtags are removed.
- `Today in History` is bold and linked to `https://t.me/HistoryNewsroom`.
- `Source:` is shown with the source name as a clickable link.
- No `Image:` attribution line appears in the Telegram post.
- Real historical images keep their original aspect ratio. The pipeline never crops the image to 16:9.
- Images are only resized/recompressed when Telegram upload limits require it.
- Telegram Bot API Rich Messages are used for heading, paragraph, link, and photo blocks, with the standard `sendPhoto` path as a fallback.
- Image attribution data is retained internally in `state/posted_state.json` for record-keeping even though it is not printed in the post.

## Example post structure

```text
[real historical photograph]

September 21, 1745 🇬🇧 Prestonpans

Nikita Khrushchev Elected Soviet Leader

Six months after the death of Soviet leader Joseph Stalin, Nikita Khrushchev succeeds him with his election as first secretary of the Communist Party of the Soviet Union.

Today in History
#SovietUnion #Leadership #PoliticalHistory

Source: Wikipedia
```

The bot does not copy the exact layout of another channel. It uses current Telegram Rich Message primitives (Bot API 10.3) to create the clean structure above.

## Content rules

The 12 supplied CSV files are the authoritative event dataset. External context is used only to clarify an event when the database description is weak, and the AI prompt is instructed not to invent dates, people, figures, quotations, motives, or political judgments.

The generated story is compact but more informative: typically 45–70 words and 3–4 sentences. If AI enrichment is unavailable, the local fallback expands a very short record only with facts already present in the dataset. The generator retries once when a first draft is under 45 words. It should read like a short historical news brief, explaining what happened and adding only the essential context needed to understand the event.

## Images

The image system looks for a real historical image, prioritizing Wikimedia Commons and optionally using Exa to improve Commons discovery. The post contains the real photograph itself, not a generated card and not a logo overlay.

Aspect ratio is preserved. If Telegram's upload constraints require a reduction in dimensions or JPEG quality, the image is scaled proportionally and never center-cropped.

## AI configuration

Cerebras uses the current `gpt-oss-120b` model by default. The project calls the documented `/v1/chat/completions` endpoint and uses structured JSON output for predictable title/story/hashtag generation.

Exa is used through `POST https://api.exa.ai/search` with highlights only when extra context is needed.

Environment variables:

```text
TELEGRAM_BOT_TOKEN=...
TELEGRAM_CHANNEL=@HistoryNewsroom
EXA_API_KEY=...
CEREBRAS_API_KEY=...
CEREBRAS_MODEL=gpt-oss-120b
USE_CEREBRAS=true
USE_EXA_CONTEXT=true
TIMEZONE=Asia/Dhaka
MAX_EVENTS_PER_DAY=20
BATCH_SIZE=10
BATCH_INDEX=1
```

## Local commands

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-dev.txt
cp .env.example .env

pytest -q
python main.py --self-test
python main.py --preview --date 2026-09-21 --batch 1
python main.py --dry-run --date 2026-09-21 --batch 1
```

## GitHub Actions

Scheduled runs remain:

- `02:00 UTC` = `08:00 Asia/Dhaka`, batch 1
- `14:00 UTC` = `20:00 Asia/Dhaka`, batch 2

Required repository secrets:

```text
TELEGRAM_BOT_TOKEN
TELEGRAM_CHANNEL
CEREBRAS_API_KEY
EXA_API_KEY (optional)
```

The bot defaults to `@HistoryNewsroom` if the channel secret is empty.

## Repository tree

```text
TodayInHistoryBot/
├── .github/
│   └── workflows/
│       └── today-in-history.yml
├── assets/
│   └── today-in-history-logo.png
├── data/
│   ├── January.csv
│   ├── February.csv
│   ├── March.csv
│   ├── April.csv
│   ├── May.csv
│   ├── June.csv
│   ├── July.csv
│   ├── August.csv
│   ├── September.csv
│   ├── October.csv
│   ├── November.csv
│   └── December.csv
├── state/
│   └── posted_state.json
├── tests/
│   ├── __init__.py
│   ├── test_core.py
│   └── test_images.py
├── .env.example
├── .gitignore
├── config.py
├── content_ai.py
├── dataset.py
├── flags.py
├── formatter.py
├── image_pipeline.py
├── image_resolver.py
├── main.py
├── requirements-dev.txt
├── requirements.txt
├── state_store.py
├── telegram_client.py
└── README.md
```

## Privacy and safety

- Bot tokens and API keys live in GitHub Actions secrets, never in the repository.
- Only public channel posts are published; no reader data is collected.

## Tech stack

| Layer | Technology |
| --- | --- |
| Runtime | GitHub Actions |
| Language | Python |
| Publishing | Telegram Bot API |
| Editorial AI | Cerebras |

## Author

**Sudipto Kumar (Karn)**

[Portfolio](https://sudiptokumar.vercel.app) · [GitHub](https://github.com/SudiptoKumar) · [LinkedIn](https://www.linkedin.com/in/sudipto-kumar) · [Support](https://buymeacoffee.com/sudiptokumar)

## Features

| Feature | What it does |
| --- | --- |
| Discovery | Finds fresh today in history stories from trusted sources |
| Editorial ranking | Scores and selects only high-value items |
| Verification | Checks facts and sources before publishing |
| Image cards | Clean photo cards with source branding |
| Scheduling | Runs automatically on GitHub Actions |
| Deduplication | Never repeats the same story |

## How it works

1. **Discover** — collect candidate stories from trusted sources.
2. **Rank** — score relevance, freshness and materiality.
3. **Verify** — check the facts against the source.
4. **Publish** — post the selected stories to Telegram with image cards.

## Setup

Add the required secrets in GitHub Actions settings (bot token, channel and
API keys named in the workflow file), then enable the workflow. Never commit
secret values to the repository.

## Project structure

```text
.github/workflows/   Scheduled publishing workflow
*.py                 Discovery, ranking and publishing code
README.md            This file
```

