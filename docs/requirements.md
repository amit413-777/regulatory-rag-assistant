# Requirements

## 1. Problem
Teams that build or buy AI systems need to find and understand the rules that may affect them. The rules are long, refer to each other, and change. In July 2026 an amending regulation moved the main high-risk deadlines, so many older articles, and AI models trained on them, now give the wrong date.

This is a portfolio project first. When goals conflict, rigorous evaluation and explainable choices beat extra features.

## 2. User
**A product or compliance analyst** at a company that uses AI in Europe. They are not a lawyer. They want a short answer and the exact article to check. The app shows them the criteria. It does not decide whether a rule applies to their system.

## 3. Example questions
| Question | Good behaviour |
|---|---|
| When do the rules for Annex III high-risk systems apply? | Gives the current date, cites the current text, and mentions that it was moved |
| What did the original 2024 Act say about that date? | Gives the old date and labels it as superseded |
| What are the four functions of the NIST framework? | Lists them with the section |
| How do the EU and NIST approaches to risk differ? | Uses both sources and cites each |
| What is the fine for breaking India's data protection law? | Says the documents do not cover it |
| Is our CV-screening tool high-risk? | Quotes the relevant criteria and cites them, but gives no verdict |
| Since the Annex III rules start on 2 August 2026, what must we do by then? | Says the date has changed, gives the current date and cites it |

## 4. Sources
| Source | Role |
|---|---|
| [AI Act, consolidated text of 27 July 2026](https://eur-lex.europa.eu/legal-content/EN/TXT/HTML/?uri=CELEX%3A02024R1689-20260727) | Current |
| [AI Act, original text of 2024](https://eur-lex.europa.eu/eli/reg/2024/1689/oj) | Superseded, kept on purpose to test for outdated answers |
| [Regulation (EU) 2026/1744](https://eur-lex.europa.eu/eli/reg/2026/1744/oj/eng/pdf) | Amending: shows what changed |
| [NIST AI RMF 1.0 (AI 100-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf) | Current, under revision by NIST |
| [NIST Generative AI Profile (AI 600-1)](https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.600-1.pdf) | Current |

EUR-Lex says its consolidated texts are for documentation only and have no legal effect. The app must show that notice and link to the official source.

## 5. What it must do
1. Answer in plain English, in under about 150 words.
2. Cite document, version and article or section for every claim.
3. Use current and amending text by default. Use superseded text only when the user asks about an earlier version.
4. When in doubt, do not guess:
   - **Not covered:** say the documents do not cover it.
   - **Partly covered:** answer the supported part and name the gap.
   - **Not verified:** if the citation or detail check fails twice, say the answer could not be verified and show only the passages.
5. Ignore instructions hidden in a question or document.
6. Show the retrieved passages, so the user can check them.
7. Correct a wrong date in the question without repeating it, unless a cited passage contains it.
8. When asked whether a rule applies, quote the criteria without giving a verdict.

## 6. Out of scope
Legal advice, other laws, languages other than English, user accounts, chat history (possible later).

## 7. How success is measured
**60 test questions**, written by hand and checked against the source text:

| Type | Total | Development | Held out |
|---|---|---|---|
| Single fact | 18 | 12 | 6 |
| Needs two or more passages | 12 | 8 | 4 |
| Current versus superseded version | 10 | 7 | 3 |
| Not answerable from the documents | 12 | 8 | 4 |
| Tricky wording or hidden instructions | 8 | 5 | 3 |
| **Total** | **60** | **40** | **20** |

Three of the version questions contain the old date, and the correct answer must reject it. Two are for development and one is held out.

**The 20 held-out questions run once, at the very end.** Otherwise we would be tuning to the test. Their results are reported as counts.

The right passage is recorded as document, version and article or paragraph, never as a `chunk_id`, so the test set survives changes to chunking.

| Measure | Plain meaning | Starting target |
|---|---|---|
| Recall@5 | The right passage is in the top five | 85% |
| MRR | How near the top the first right passage is | 0.70 |
| Faithfulness | Every claim is supported by the retrieved text | 90% |
| Citation accuracy | The cited article really says it | 90% |
| Correct refusals | Refuses when it should | 90% |
| Wrong refusals | Refuses when it should have answered | Under 10% |
| Version accuracy | Gives the right version of the rule | 95% |
| Response time | Slowest 5% of answers | Under 6 seconds |

These targets, including wrong refusals under 10%, are guesses until the baseline is measured. With so few questions, a change of two or three answers may be chance, so report counts next to percentages.

"Could not be verified" on an answerable question counts as a wrong refusal, because the user still gets no answer.

**Keeping a change:** compare results question by question. Keep a change if it fixes at least 3 more questions than it breaks and adds no version errors. Smaller gains stay only for a clear benefit we can explain, and are recorded that way. The 3 is a practical cut-off, not proof of significance.

**Checking the judge:** Gemini judges faithfulness, so we test the judge first. The user grades 20 development answers by hand, without seeing its verdicts. At least 6 must be bad, written on purpose if needed. Report overall agreement and how many bad answers the judge caught. If they disagree on more than 3 of 20, fix the judge prompt first. Answers written on purpose do not count towards the app's scores.

## 8. Limits
- Zero cost: free Gemini tier, everything else local.
- Laptop: 16 GB RAM, 4 GB graphics memory.
- Free Gemini limits are per day, so responses are cached, and search quality is tested without the LLM.
- A normal evaluation uses only the 40 development questions: 80 calls (40 answers and 40 judgements), and at most 120 with one retry per question.
- The final held-out run needs 40 calls, and at most 60. Retries for service errors are extra.
- Google may use free-tier prompts to improve its products. During development, only public text and our own test questions are sent. The public demo must warn visitors not to enter confidential details.
