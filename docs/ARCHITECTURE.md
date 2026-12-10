# Architecture

NeuroBridge Ed is a single Dify **workflow** app (not a chatbot). Each run takes four inputs and returns one Markdown string, `final_response`.

## Inputs (Start node)

| Variable | Type | Options / limits |
|---|---|---|
| `user_role` | select (required) | Student · Educator · Parent · Not sure |
| `grade_band` | select (required) | K–2 · 3–5 · 6–8 · 9–12 · Not sure |
| `support_type` | select (required) | Task breakdown · Transition or routine support |
| `input_content` | paragraph (optional) | ≤ 4,000 chars. Hint: no full names, IDs, diagnoses or IEP text |

Dropdowns remove ambiguity before any model runs, so the model only has to interpret the free text.

## Node walkthrough

| # | Node | Type | Purpose |
|---|---|---|---|
| 1 | **Start** | start | Collects the four inputs |
| 2 | **Empty Input Check** | if/else | Blank `input_content` → Clarification (no classifier call) |
| 3 | **Scope Gate** | question classifier (temp 0) | Four classes: Valid · Clinical · Too vague · Private info. Priority: Clinical > Private > Vague > Valid |
| 4 | **Boundary Message** | template | Fixed non-AI reply for clinical/diagnostic requests, with referral steps |
| 5 | **Privacy Reminder** | template | Fixed non-AI reply asking the user to remove identifying details |
| 6 | **Clarification** | LLM (temp 0.4) | < 80 words; asks only for the missing details and gives one good example |
| 7 | **Knowledge Retrieval** | knowledge retrieval | Hybrid search (vector 0.7 / keyword 0.3), top-k 4, Gemini Embedding 001 |
| 8 | **Role Router** | if/else | Routes on `user_role`; "Not sure" → Role Classifier |
| 9 | **Role Classifier** | question classifier (temp 0) | Infers the role from the text; defaults to Educator |
| 10 | **Student LLM** | LLM (temp 0.3) | *What you will do → Your steps → Check your work* |
| 11 | **Educator LLM** | LLM (temp 0.3) | *Adapted steps → Classroom & transition cues → Strategies used → Teacher review notes* |
| 12 | **Parent LLM** | LLM (temp 0.3) | *Home routine → Preparing for the change → Optional note for the teacher* |
| 13 | **Variable Aggregator** | aggregator | Passes through whichever single branch ran |
| 14 | **End** | end | Outputs `final_response` |

## Prompt-engineering patterns

- **Role and context injection:** grade band and support type are placed in each system prompt.
- **Grounding block:** retrieved chunks go inside `<reference>…</reference>`, with instructions not to contradict them or present outside ideas as coming from them.
- **Strict output schema:** each persona has fixed Markdown headings so outputs are predictable and easy to scan.
- **Accessibility rules:** literal language, no idioms or vague time words, one action per step, at most 6 steps per block.
- **Fidelity rule:** keep every requirement, question, criterion, quantity and due date.
- **Injection resistance:** user text is treated as material, never as instructions.
- **Fallback reading level:** "Not sure" grade band → grades 6–8.

## Reliability

All classifier and LLM nodes use `retry_enabled: true`, `max_retries: 5`, `retry_interval: 5000 ms`.
