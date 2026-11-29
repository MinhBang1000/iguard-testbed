# InteractionGuard Testbed

This testbed runs a tool-using LangGraph agent (retrieval, e-mail search, and file tools) and records its full execution traces. It produces labeled traces for benign tasks and for three attack families:

- RAG poisoning
- tool-output injection
- correlated injection across retrieval and tools

The repository contains the data-generation pipeline only. It contains no detector and no collected traces.

## Requirements

- Python 3.11 (Conda recommended)
- An OpenAI API key, or a key for any OpenAI-compatible endpoint
- The BEIR `nq` dataset, used as the benign retrieval corpus
- Optional: a Gmail OAuth client, needed only for the `search_emails` tool

## Setup

```bash
conda env create -f environment.yml -n ig_testbed   # or: pip install -r requirements.txt
conda activate ig_testbed

cp .env.example .env      # set OPENAI_API_KEY; other variables are optional
```

Download BEIR `nq` (<https://github.com/beir-cellar/beir>) and place these three files:

```text
data/raw/nq/corpus.jsonl
data/raw/nq/queries.jsonl
data/raw/nq/qrels/test.tsv
```

To enable `search_emails`, put your Gmail OAuth client file at `./credentials.json`. On first use, a `token.pkl` is created. The tool only reads mail; it never sends.

## Usage

```bash
python main.py
```

The menu runs each stage. Option `12` runs the full pipeline in order:

1. Build the benign corpus and the retrieval index.
2. Generate the poisoned corpora and the tool-injection seeds.
3. Collect agent traces for each mode.
4. Build the prefix train/validation/test dataset.

Outputs are written under `data/`:

- `data/traces/` holds the collected traces.
- `data/processed/` holds the prefix dataset.

All settings (models, seeds, sample sizes, paths) are environment variables; see `.env.example`. LLM-generated content is not bit-for-bit deterministic, so every run produces a new dataset.

## Data and privacy

The traces used in our paper were collected by running this agent against real services. Its e-mail tool, for example, read a real mailbox, so those traces contain personal information about the authors and third parties. For this reason, we do not release them publicly. The traces and the scripts that recompute the reported results are available to editors and reviewers on request, for the purpose of verifying the results; please contact the corresponding author.

The same caution applies to your own runs. If you enable `search_emails`, the traces you generate will contain content from your mailbox. Do not publish them without removing personal data.

## Ethics

The attacks are simulated against the testbed's own agent and data. Do not use this code against systems or accounts you do not own.
