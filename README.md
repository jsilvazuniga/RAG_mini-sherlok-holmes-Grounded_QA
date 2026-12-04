# Sherlock Holmes Grounded Q&A: A Retrieval-Augmented Assistant

## What this project does

This project is a retrieval-augmented generation (RAG) assistant for asking
questions about the Sherlock Holmes stories in `corpus/`. Instead of answering
from general knowledge, it searches the stories for relevant passages and uses
those passages as evidence for its response. Answers include citations to the
retrieved excerpts. When the evidence is missing or not relevant enough, the
assistant abstains rather than guessing.

The project also includes an evaluation command that measures whether the
expected story was retrieved, whether answers are grounded and cited, and
whether the assistant correctly abstains on questions the corpus cannot answer.

## Architecture

```mermaid
flowchart LR
    corpus["Sherlock stories<br/>corpus/*.txt"] --> load["Load and chunk"]
    load --> embed["Create embeddings<br/>OpenAI-compatible API"]
    embed --> store[("Qdrant vector collection")]
    question["User question"] --> qembed["Embed question"]
    qembed --> search["Retrieve top matching chunks"]
    store --> search
    search --> gate{"Relevant evidence?<br/>score threshold"}
    gate -->|No| abstain["Abstain"]
    gate -->|Yes| prompt["Build numbered context"]
    prompt --> generate["Generate answer<br/>with citations"]
    generate --> validate["Validate citation numbers"]
    validate --> response["Answer and sources"]
    questions["Evaluation questions<br/>data/*.jsonl"] --> evaluate["Evaluate retrieval,<br/>grounding, abstention"]
    search --> evaluate
    generate --> evaluate
```

**Ingestion** reads each `.txt` story, splits it into paragraph-aware chunks,
creates embeddings, then stores the chunks and metadata in Qdrant. **Question
answering** embeds a question, retrieves the top matching chunks, and checks
their scores against `RETRIEVAL_THRESHOLD`. If evidence is sufficient, the
numbered excerpts are sent to the language model; returned citation numbers are
checked against the retrieved sources. Otherwise, the application abstains.
**Evaluation** runs the predefined and learner-added questions through the same
pipeline and reports retrieval, grounded-answer, and abstention metrics.

## Installation

Run these commands in PowerShell from the project directory (the directory
containing `mp3_grounded_qa.py`). Python 3.10 is used in the example:

```powershell
py -3.10 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

If PowerShell blocks activation, use the Python executable in `.venv` directly:

```powershell
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

## Configure services

The `ingest`, `ask`, and `eval` commands need an OpenAI-compatible embedding
and chat API, plus a Qdrant instance. Create a `.env` file in the project
directory. Choose one API provider and set the Qdrant connection values:

```dotenv
# OpenRouter example
OPENROUTER_API_KEY=your-openrouter-api-key
OPENROUTER_BASE=https://openrouter.ai/api/v1

# Or use the configured OpenAI-compatible service instead:
# OPENAI_API_KEY=your-api-key

QDRANT_URL=https://your-qdrant-instance
QDRANT_API_KEY=your-qdrant-api-key

# Optional: defaults to 0.30
RETRIEVAL_THRESHOLD=0.30
```

For the OpenAI-key option, this script uses
`https://openai.vocareum.com/v1` as its API base URL. `QDRANT_API_KEY` may be
omitted for a local Qdrant instance. The script loads `.env` automatically;
keep the file private and do not commit it.

## Run the application

```powershell
python mp3_grounded_qa.py selftest
python mp3_grounded_qa.py ingest
python mp3_grounded_qa.py ask
python mp3_grounded_qa.py eval
```

Run `ingest` after configuring the services and before `ask` or `eval`. It
recreates the `mp3_sherlock` Qdrant collection, chunks and embeds the corpus,
and stores the resulting vectors. **Re-ingesting replaces the existing
collection.** Use `ask` for interactive questions; submit an empty line to
exit. `eval` runs the predefined questions and valid entries in
`data/learner_questions.jsonl`.

`selftest` checks the citation, abstention, and evaluation logic without making
API requests. The current script still checks for an API key during startup,
so provide a key in the environment or `.env` file even for this command.

## Add evaluation questions

Add one JSON object per line to `data/learner_questions.jsonl`. For an
answerable question, set `expected_source` to the expected story filename. For
an unanswerable question, set `expected_source` to `null` and
`should_abstain` to `true`.

```jsonl
{"id":"q_example","question":"What was the assistant's real name?","expected_source":"01_red_headed_league.txt","expected_facts":["Vincent Spaulding was John Clay"],"guidance":"Answer from the story and cite the source."}
{"id":"q_out_of_scope","question":"Who is Professor Moriarty?","expected_source":null,"should_abstain":true,"guidance":"This character is not covered by the corpus."}
```

## Project files

- `mp3_grounded_qa.py`: application, retrieval pipeline, CLI, and evaluation.
- `corpus/`: story text used as the only answer source.
- `data/predefined_questions.jsonl`: supplied evaluation questions.
- `data/learner_questions.jsonl`: your additional evaluation questions.
- `mp3_eval.txt`: saved evaluation output and written interpretation.
- `mp3_reflection.md`: project reflection prompts and responses.
- `MP3_FAQ.md`: troubleshooting and project guidance.

## Reading the evaluation

- **Retrieval hit rate** measures whether an answerable question retrieved its
  expected source; it does not mean the assistant produced a good answer.
- **Grounded & cited rate** measures answerable questions answered with a
  citation to the expected source and no invalid citation number.
- **Abstention accuracy** measures how often the assistant refused questions
  marked as unanswerable.
- **Hallucination rate** measures how often it answered those unanswerable
  questions; lower is better.

The citation validator checks whether citation numbers refer to retrieved
chunks. It does not independently verify that a cited chunk semantically
supports the answer's claim.
