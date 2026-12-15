# RegAssist

A chatbot that answers questions about UK banking regulation documents, cites the page each answer comes from, and says "I don't know" when the answer isn't in the documents.

The project has two halves:

1. **Build it:** a retrieval-augmented generation (RAG) pipeline.
2. **Validate it:** test it the way a bank's model risk team would, with a golden dataset, retrieval recall, faithfulness checks, an LLM judge, and prompt injection tests.

## Status

In progress.

## Setup

Requires Python 3.11 or later.

```powershell
git clone https://github.com/dranjuravees/regassist.git
cd regassist
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
copy .env.example .env    # then add your Anthropic API key to .env
```

## Roadmap

- [x] Day 1: plan and concepts
- [x] Day 2: project setup and first commit
- [ ] Day 3: first call to Claude
- [ ] Day 4: chat with memory and a web interface
- [ ] Day 5: load and chunk PDFs
- [ ] Day 6: embeddings and search
- [ ] Day 7: answers with citations
- [ ] Day 8: golden dataset and first metrics
- [ ] Day 9: LLM judge, robustness and injection tests
- [ ] Day 10: validation report and release