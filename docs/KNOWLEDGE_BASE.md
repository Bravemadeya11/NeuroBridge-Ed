# Knowledge Base

The **Knowledge Retrieval** node grounds every role's output in evidence-based practices (EBPs) for autistic and neurodivergent learners. The knowledge base itself is **not included** in this repo: Dify dataset IDs are tied to a workspace, and the source documents belong to their publishers.

## Source material

The team curated and trimmed short, practical documents such as **AFIRM (Autism Focused Intervention Resources & Modules)** brief packets. AFIRM is published by the National Clearinghouse on Autism Evidence & Practice (NCAEP) at UNC's Frank Porter Graham Child Development Institute. Strategies the prompts expect to find include:

- Task Analysis
- Visual Supports (visual schedules, first-then boards)
- Antecedent-Based Interventions (advance notice, priming)
- Prompting
- Reinforcement
- Social Narratives
- Self-Management

> Add your exact source list here (title, publisher, URL, date accessed) so the grounding is fully traceable.

## Rebuilding it in Dify

1. **Knowledge → Create Knowledge → Import from file.** Upload the trimmed PDFs or text files.
2. **Chunking:** general mode, about 500–800 tokens with about 10% overlap. Keep each strategy's "what it is / steps / example" together.
3. **Index method:** High Quality, embedding model `gemini-embedding-001`.
4. **Retrieval setting:** Hybrid Search, weights **0.7 semantic / 0.3 keyword**, Top K **4**, rerank off.
5. Open the workflow, select the **Knowledge Retrieval** node, remove the old dataset and add yours.

## Curation tips

- Trim each packet to the practical parts: definitions, steps and examples. Drop citations pages and long research summaries, which add noise to retrieval.
- Use clear file names (`AFIRM_Visual_Supports_Brief.pdf`) so retrieved chunks are easy to trace.
- Test retrieval with the *Recall Testing* tab using queries like "noisy lab station transition" or "multi-step math worksheet".
