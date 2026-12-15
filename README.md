# RegAssist

A chatbot that answers questions about UK banking regulation documents, cites the page each answer comes from, and says "I don't know" when the answer isn't in the documents.

The project has two halves:

1. **Build it:** a retrieval-augmented generation (RAG) pipeline.
2. **Validate it:** test it the way a bank's model risk team would, with a golden dataset, retrieval recall, faithfulness checks, an LLM judge, and prompt injection tests.

## Status

In progress.

## Roadmap

- [x] Day 1: plan and concepts
- [ ] Day 2: project setup and first commit
- [ ] Day 3: first call to Claude
- [ ] Day 4: chat with memory and a web interface
- [ ] Day 5: load and chunk PDFs
- [ ] Day 6: embeddings and search
- [ ] Day 7: answers with citations
- [ ] Day 8: golden dataset and first metrics
- [ ] Day 9: LLM judge, robustness and injection tests
- [ ] Day 10: validation report and release