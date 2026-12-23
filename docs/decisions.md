# Decisions

The main design choices, why we made them, and what we rejected.

| # | Decision | Why | What we rejected |
|---|---|---|---|
| 1 | No LangChain or LlamaIndex | Keeps every step visible, testable and easy to explain | Frameworks: faster to start, but they hide how each step works. LangGraph comes in Project 3. |
| 2 | Read the AI Act from HTML, not PDF | HTML keeps the articles and paragraphs, so citations are exact | PDF: page breaks and columns damage the structure |
| 3 | `pdfplumber` for the NIST PDFs | Permissive licence, good with tables | PyMuPDF: faster, but its AGPL licence is awkward for client work |
| 4 | Split by article and paragraph, then by size | Legal rules have natural boundaries, and a rule cut in half can change meaning | Fixed size only: simple, kept as the baseline to compare against |
| 5 | NumPy first, Qdrant later | A small index does not need a database, and we can show when it starts to help | Qdrant from day one: adds a tool before there is a need |
| 6 | Local embeddings | Free, private, no daily limit | Gemini embeddings: possibly better, but they use up the free quota |
| 7 | Keep the superseded law in the index | It creates a real, testable failure | Deleting it: easier, but proves nothing |
| 8 | Evaluate before improving | Without a baseline no improvement can be proved | Adding features first |
| 9 | Portfolio project first | Settles conflicts between depth and polish | Product first: more features, less evidence |
| 10 | The user is a product or compliance analyst | Fits the author's background, so they can judge the answers | Lawyers: would expect legal advice |
| 11 | Quote the criteria, give no verdict | Useful without giving legal advice | Refusing: unhelpful. A verdict: legal advice |
| 12 | Three statuses: current, amending, superseded | The amending law is in force but describes a change, and explains that a date moved | Two statuses: the amending law fits neither |
| 13 | Record right passages by article or paragraph | The test set survives new chunking | `chunk_id`: breaks when chunking changes |
| 14 | When in doubt, refuse, with separate outcomes | A wrong legal date costs more than a missing answer, and each message stays true | One refusal message: may wrongly say the documents do not cover it |
| 15 | Check dates, numbers and article references in code | Catches a real citation with a wrong date, with no extra call | Checking only that the chunk was retrieved |
| 16 | No exception for dates in the question | An exception would let the model confirm an outdated date | Allowing the user's date: simpler answers, but unsafe |
| 17 | One shared retry per question | Limits calls and response time | One retry per check: more calls |
| 18 | Low score threshold plus `not_covered` | Scores measure relevance, not whether the question is answered | Threshold only: misses related but unhelpful passages |
| 19 | Run the held-out questions once, at the end | Results that guide later work are no longer held out | Scoring after phases 6, 7 and 8 |
| 20 | Keep a change at 3 more fixes than breaks and no new version errors | One question in 40 may be chance | Any increase in the score |
| 21 | Test the judge on 20 hand-graded answers, at least 6 bad | Shows whether the judge catches errors | Trusting the judge, or testing it mostly on good answers |
| 22 | Wrong refusals under 10% until the baseline | Gives a starting target to review | No target: refusing too often would go unnoticed |
| 23 | Detect questions about an earlier version with simple rules in code | Easy to explain, and tested on the version questions | An extra model call: uses quota and adds time |
| 24 | Checks only log failures in the baseline. Retrying and blocking come later | Shows how often the model fails, so the benefit of blocking can be measured | Blocking from the start: hides the baseline failure rate |
| 25 | "Could not be verified" on an answerable question is a wrong refusal | The user still gets no answer | Leaving it out: makes the app look better than it is |
| 26 | Local page in phase 8, public demo with a daily question limit in phase 9 | Keeps early work simple, and the limit protects the free Gemini quota | Public from the start: adds work before the answers are good |
