# Architecture

The system has two paths. **Indexing** runs once, or when a law changes. **Answering** runs for every question.

## 1. Indexing
```mermaid
flowchart LR
    A[Official HTML and PDF] --> B[Parse into articles and sections]
    B --> C[Split into chunks]
    C --> D[Add version details]
    D --> E[Create embeddings]
    E --> F[(Vector index)]
    D --> G[(Keyword index)]
```

Each chunk stores:

| Field | Example | Why |
|---|---|---|
| `chunk_id` | `aiact-2026-art113-p1` | Links each citation to its passage |
| `document` | EU AI Act | Shown in the citation |
| `version` | 2026-07-27 | Tells versions apart |
| `status` | `current`, `amending` or `superseded` | Stops outdated answers |
| `section` | Article 113 | Shown in the citation |
| `paragraphs` | List of paragraphs covered | Matches chunks to the test set, however the text is split |
| `url` | EUR-Lex link | Lets the user check |
| `text` | The passage | Searched and sent to the model |

## 2. Answering
This is the finished design. Section 3 shows when each part is added.

```mermaid
flowchart TD
    Q[Question] --> S[Input checks]
    S --> V[Choose version: current and amending by default]
    V --> K[Keyword search]
    V --> D[Vector search]
    K --> M[Merge the two lists]
    D --> M
    M --> R[Rerank the best 20, keep 5]
    R --> E{Score above threshold?}
    E -- No --> N[Say the documents do not cover it]
    E -- Yes --> G[Gemini writes a cited answer or returns not_covered]
    G -- not_covered --> N
    G -- Full or partial answer --> C{Citations and details valid?}
    C -- Yes --> A[Answer with sources, naming any gap]
    C -- No, first time --> G
    C -- No, second time --> P[Say it could not be verified, show only the passages]
```

| Step | Tool | Why it is there |
|---|---|---|
| Choose version | Simple rules in code | Detects questions about an earlier version. Tested on the version questions |
| Keyword search | BM25 | Finds exact terms such as "Article 50" |
| Vector search | `bge-small-en-v1.5` | Finds the same meaning in different words |
| Merge | Reciprocal rank fusion | Combines two lists whose scores cannot be compared |
| Rerank | Small cross-encoder | Reads question and passage together, so it is more accurate but slower |
| Evidence check | Low score threshold, set on development questions, plus `not_covered` from Gemini | The threshold stops unrelated questions. Gemini catches passages that are related but do not answer the question |
| Answer | Gemini Flash-Lite | Free, and only has to use the text it is given. Amending passages are labelled in the prompt |
| Citation check | Plain code | Confirms each cited chunk was actually retrieved |
| Detail check | Plain code | Confirms every date, number and article reference appears in a cited chunk, after normalising formats |

The two checks share one retry per question. They do not prove that a passage supports a claim, so that is measured offline as citation accuracy and faithfulness.

The detail check has no exception for dates in the question. Otherwise the model could confirm a user's outdated date.

## 3. Build order
We do not build all of this at once.

| Stage | What is added |
|---|---|
| Baseline (phase 5) | Fixed-size chunks, embeddings, NumPy search, cited answer or `not_covered`. The citation and detail checks only log failures |
| Improvement 1 | Split by article and paragraph, compared with fixed size |
| Improvement 2 | Version filter using the three statuses |
| Improvement 3 | Keyword search and merging |
| Improvement 4 | Reranking |
| Improvement 5 | Evidence score threshold |
| Improvement 6 | Citation and detail checks retry once, then block the answer |
| Improvement 7 | Qdrant instead of NumPy, compared for speed |
| Production (phase 8) | Input checks |

Each improvement stays only if it fixes at least 3 more development questions than it breaks and adds no version errors, or if it gives a clear benefit we can explain.

**Interface:** a simple local page in phase 8. In phase 9, a public demo with a daily question limit goes live before the project is published.

## 4. What can go wrong
| Failure | How we notice | What we do |
|---|---|---|
| Old rule given as current | Version questions | Filter on `status` |
| Right passage not found | Recall@5 | Change chunking, add keyword search |
| Passage found, answer wrong | Faithfulness | Improve the prompt, send fewer passages |
| Invented citation | Citation check in code | Retry once, then show only the passages |
| Wrong date, number or article | Detail check in code | Retry once, then show only the passages |
| User's outdated date accepted | Old-date questions | Tell the model to correct the date, and keep the detail check strict |
| Instruction hidden in a question or document | Tricky questions | Mark documents as data, give the model no tools |
| Gemini limit reached or service down | Error rate | Retry with increasing waits, use the cache, then show passages only |
| The law changes again | Manual check of EUR-Lex | Add the new version, mark the old one superseded, re-run the evaluation |

## 5. At 100 times the size
To be answered with our own measurements in phase 8. The starting view:
- **First to break:** the daily Gemini limit, not search.
- **Search:** NumPy compares the question with every chunk. An approximate index (HNSW in Qdrant) avoids that.
- **Reranking:** runs on every question, so it needs batching or its own service.
- **Repeated questions:** a cache helps, but must be cleared when the law changes.

## 6. Link to the other projects
Every model call goes through one function, `call_llm()`. It records the question, chunks, tokens, time and model. Project 2 will analyse these records, and Project 4 will replace this function with a gateway.
