# Running a review batch (for a teammate with their own Groq key)

**Status:** the original Task 14 run is finished. Its 20 answers are in
`cases/`, with the summary and traces in `runs/latest/`. That is the
historical submission: don't replace or edit it. Use this guide only for a
new review run, which is saved separately under `runs/reviews/`.

**Why your own key:** Groq's free tier has a daily token quota shared across
the whole account, and one account's quota ran out during the original run.
Rotating API keys on the *same* account doesn't reset it.

## 1. Get the code

```bash
git clone https://github.com/Namans12/RingSleuth.git
cd RingSleuth
git switch master
git pull
```

All current work is on `master`. The old `tigergraph-fraud-agent` branch was
merged and deleted.

## 2. Get the dataset

`transactions.csv`, `identity.csv`, `closed_cases_history.csv`, `case_pack.csv`
are gitignored (too large / benchmark integrity) — you already have these
from the hackathon dataset download. Place all four **directly in the repo
root** (`RingSleuth/`, the folder you just cloned — not inside any
subfolder).

## 3. Set up Python

Python 3.12. From the repo root:

```bash
python -m venv .venv
# Windows:
.venv\Scripts\activate
# Mac/Linux:
source .venv/bin/activate

pip install -r requirements.lock
```

Install [Ollama](https://ollama.com) and pull the embedding model, which is
needed even when Groq is the LLM:

```bash
ollama pull nomic-embed-text
```

## 4. Configure `.env`

Copy `.env.example` to `.env` in the repo root and fill in:

- `TG_HOST`, `TG_USERNAME`, `TG_PASSWORD`: **ask Naman for these directly**,
  and confirm which TigerGraph workspace to use. A clean rerun needs a
  dedicated review workspace. In the original one, vector search can still
  retrieve cases from earlier runs. Don't run the setup or load scripts
  against the original workspace.
- `GROQ_API_KEY` — **your own Groq key, from your own account** (not
  Naman's — that's the whole point). Free tier is fine:
  https://console.groq.com/keys
- Leave `GROQ_MODEL=openai/gpt-oss-120b` and the rest as in `.env.example`.

## 5. Sanity-check the connection (optional but recommended)

```bash
python -c "
import asyncio
from dotenv import load_dotenv
load_dotenv()
from src.tg_client import TigerGraphMCP
async def main():
    async with TigerGraphMCP() as tg:
        print('TigerGraph OK:', bool(await tg.gsql('HELP')))
asyncio.run(main())
"
```

## 6. Run the batch

Pick a new label for the run and use it everywhere this guide says
`review-YYYYMMDD` (letters, digits, `_` and `-` only, 60 characters at most):

```bash
python -m scripts.run_batch --run-id review-YYYYMMDD
```

This runs all 20 cases through the LangGraph investigation flow and writes:

- `runs/reviews/review-YYYYMMDD/cases/HHG-001.json` … `HHG-020.json`
- `runs/reviews/review-YYYYMMDD/traces/HHG-001.trace.json` … (one per case)
- `runs/reviews/review-YYYYMMDD/batch_summary.json`

Cases are written to the graph with `REVIEW-review-YYYYMMDD-HHG-*` IDs, so
the original case vertices aren't replaced. The script refuses to reuse an
existing label unless you pass `--merge`.

**Expect ~4-5 minutes per case** (mostly graph queries, a couple of LLM
calls), so the full run is roughly **1.5-2 hours**. It's fine to leave it
running unattended.

**If a case fails** (rate limit, a transient TigerGraph hiccup), the script
keeps going and records it under `errors` in that run's
`batch_summary.json`. A failed trace is recorded there too, even though the
answer file is kept. Once the batch finishes, rerun just the listed cases
with the **same label**:

```bash
python -m scripts.run_batch --run-id review-YYYYMMDD --case-ids HHG-011,HHG-013 --merge
```

`--merge` keeps the already-succeeded cases in the summary and only
replaces the ones you're rerunning — it won't redo work or drop results.

**If you get killed/interrupted partway through:** verify the python
process actually exited before rerunning (`Get-Process python` /
`ps aux | grep python`) — a "stopped" background job doesn't always
kill the underlying process, and two runs hitting TigerGraph/Groq at once
will cause new failures. Kill any stray one manually if it's still there.
Then start again with a **new label**: the summary is only written when a
batch finishes, so the interrupted run won't have a complete one.

## 7. Validate before sending back

```bash
python -m src.run.validate_outputs runs/reviews/review-YYYYMMDD/cases
```

Should print `20/20 files passed.` If anything fails, paste the output back
— don't try to hand-fix a JSON file.

## 8. Sanity-check the verdict distribution

```bash
python -c "
import json
from pathlib import Path
for f in sorted(Path('runs/reviews/review-YYYYMMDD/cases').glob('HHG-*.json')):
    d = json.load(open(f, encoding='utf-8'))['case']
    print(f'{f.stem}: {d[\"verdict\"]:10s} prob={d[\"fraud_probability\"]:.2f} pattern={d[\"pattern\"]}')
"
```

You should see a real mix of `fraud`/`uncertain`/`legitimate` — **not**
every single case scoring `fraud` at 0.7+. (Two calibration bugs,
since fixed, caused exactly that; if you still see it, stop and ping Naman
rather than pushing.)

## 9. Push it back

Push the run on its own branch, not to `master`:

```bash
git switch -c review/review-YYYYMMDD
git add -f runs/reviews/review-YYYYMMDD/
git commit -m "Add review batch review-YYYYMMDD"
git push -u origin review/review-YYYYMMDD
```

`runs/reviews/` is gitignored so review runs aren't committed by accident,
which is why `-f` is needed here. Don't add anything under `cases/` or
`runs/latest/`.

Then let Naman know it's done, and which label you used.
