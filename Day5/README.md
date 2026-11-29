# SpiceRoute Restaurant — Day 5: Memory + RAG (Single Agent)

AI Agents Workshop · Level 2 – Single Agent · Session 3 of 3

## 1. What this project demonstrates

One single agent for a fictional Indian restaurant, **SpiceRoute Restaurant**, that combines:

- **Conversation memory**: LangGraph `InMemorySaver` + `thread_id` (same thread remembers, a new thread does not).
- **RAG (Retrieve → Augment → Generate)**: restaurant facts stored in **ChromaDB** as embeddings, retrieved by meaning, and used to ground the LLM's answers.
- **Business tools**: `search_faq` (RAG), `get_price`, `get_opening_hours`, and `place_order` (demo only, no real order is placed).
- **Automated retrieval tests**: 24 paraphrased questions checked against the real vector store.
- **Bonus: RAG over your own PDF** (Section 13): upload any text-based PDF, ask questions answered with page citations, and chat with a memory-enabled PDF agent.

It stays within Day 5: one agent, no multi-agent orchestration.

## 2. Files

| File | Purpose |
|---|---|
| `SpiceRoute_Day5_Memory_RAG.ipynb` | The Google Colab notebook (13 sections) |
| `businessfacts.txt` | 25 restaurant facts, format `FACT_ID \| CATEGORY \| FACT_TEXT` |
| `tests.csv` | 24 test questions with `question`, `expected_fact_id`, `expected_keyword` |
| `SpiceRoute_Day5_Project.zip` | The notebook, `businessfacts.txt` and `tests.csv` together |
| `SpiceRoute_Menu_Sample.pdf` | Optional 2-page sample PDF for the Section 13 demo (not in the ZIP) |

`businessfacts.txt` and `tests.csv` are a matched pair. The tests refer to fact IDs and wording in that exact file, so do not mix them with other versions.

## 3. How to open it in Google Colab

1. Go to https://colab.research.google.com
2. File → Upload notebook → choose `SpiceRoute_Day5_Memory_RAG.ipynb`.

## 4. API keys required

Only one: a free **Groq** API key from https://console.groq.com/keys

1. In Colab, click the 🔑 icon in the left sidebar.
2. Add a new secret named `GROQ_API_KEY` and paste your key as the value.
3. Switch on **Notebook access**.

If no secret is found, the notebook asks for the key in a hidden input box. Never paste a key into a code cell. Embeddings (`all-MiniLM-L6-v2`) run locally, so no other key is needed. A Hugging Face token is optional and only silences a warning.

## 5. How to upload the supporting files

1. Open the Files panel (folder icon) in Colab and **delete any old `businessfacts.txt` and `tests.csv`**.
2. Run the notebook. In Section 3 an upload button appears: choose `businessfacts.txt`.
3. In Section 11 an upload button appears: choose `tests.csv`.

To replace an old copy without deleting it manually, set `FORCE_UPLOAD = True` in Section 3 and re-run.

## 6. How to execute the notebook

1. Run the cells **from top to bottom** (Runtime → Run all, or Shift+Enter cell by cell).
2. If Colab asks you to restart the session after the install cell, restart once and continue from the next cell.
3. Section 2.4 picks the first working Groq model from `GROQ_MODEL_CANDIDATES` (`openai/gpt-oss-120b`, then `openai/gpt-oss-20b`). Groq retires models from time to time, so if every candidate fails, update the list from https://console.groq.com/docs/models
4. The Groq free tier can rate-limit if the agent demos run very quickly. Wait a moment and re-run the cell.

Expected checkpoints:

- Section 3: "Loaded 25 facts".
- Section 5: "No duplicates - safe to re-run".
- Section 9: thread A remembers the name; thread B does not.
- Section 11: a real accuracy figure.
- Section 12: the final checklist shows all ticks.

## 7. How to interpret the retrieval test results (Section 11)

For each question the notebook retrieves the **top 3** facts from ChromaDB.

- **PASS**: the expected fact ID is in the top 3 **and** the expected keyword appears in the retrieved text.
- **FAIL**: the `retrieved_ids` column shows what was returned instead.
- **rank_of_expected**: 1 means the best match was exactly right; 2 or 3 means it was found but ranked lower.
- **Accuracy** = passed ÷ total tests. **Top-1 rate** = share of questions where the expected fact ranked first.

If tests fail, try clearer fact wording, a different `CHUNK_SIZE`, a larger `TOP_K`, or a different `MAX_DISTANCE` (the cutoff for "relevant enough").

If the notebook stops with "tests.csv does not match businessfacts.txt", the two files come from different versions. Delete both in the Files panel and upload the pair from the ZIP.

## 8. PDF demo (Section 13, bonus)

1. Run Sections 2 and 5-6 first (the PDF demo reuses the models, `build_store` and the `ask` helper).
2. In Section 13.1 click the upload button and choose a PDF. Use `SpiceRoute_Menu_Sample.pdf` to try it quickly, or any PDF that has selectable text.
3. Section 13.3 answers example questions with page citations. Edit `PDF_QUESTIONS` to match your PDF. A question the PDF cannot answer returns "not found" instead of a guess.
4. Sections 13.4 and 13.5 let you type your own questions, and chat with a PDF agent that remembers earlier messages in the same thread.
5. Re-running Section 13.2 resets the PDF collection, so chunks are never duplicated. To use a different PDF, re-run 13.1 and 13.2.

Limits: scanned or image-only PDFs have no extractable text (OCR is not covered in Day 5), and password-protected PDFs must be unlocked first. The PDF is stored in its own ChromaDB collection (`pdf_demo`), separate from the restaurant facts.

## 9. Saving your work

- **Google Drive**: File → Save a copy in Drive.
- **GitHub**: File → Save a copy in GitHub, then add `businessfacts.txt` and `tests.csv` to the same repository.
- Colab Secrets are not stored in the notebook, so your API key stays private.
