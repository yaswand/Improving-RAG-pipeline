## What the new functions do
| Function | Purpose |
|---|---|
| `load_model` | Loads a cross-encoder, with a clear error on failure |
| `split_sentences`, `token_windows` | Split text into sentences and token-safe pieces |
| `relevance_scores` | MiniLM scores for query/text pairs |
| `make_context`, `safe_generate` | Build the context; call Gemini without crashing on errors or empty replies |
| `check_retrieval`, `retrieve_relevant` | Check 1, plus one wider retry |
| `extract_claims`, `premise_windows`, `verify_claim`, `check_grounding` | Check 2 |
| `check_answer_relevance` | Check 3 |
| `build_feedback_prompt`, `evaluate`, `verified_rag` | Regeneration loop and orchestration |

## How the three checks work
A cross-encoder reads two texts together and scores the pair.

1. **Retrieval relevance (MiniLM, trained on MS MARCO):** does this passage help answer the query?
2. **Grounding (DeBERTa NLI):** given a premise (passage), is the hypothesis (claim) entailed, contradicted or neutral?
3. **Answer relevance (MiniLM again):** does the answer respond to the question? MS MARCO ranks passages, so treat this as a proxy. It says nothing about correctness.
