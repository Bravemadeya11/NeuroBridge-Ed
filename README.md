# NeuroBridge-Ed
Role-aware Dify + Gemini workflow that turns school tasks and schedule changes into literal, step-by-step supports for neurodivergent learners, educators and parents. RAG-grounded, with scope, privacy and prompt-injection guardrails.
<div align="center">

# 🧩 NeuroBridge Ed

**Turning school tasks and schedule changes into literal, step-by-step supports for neurodivergent learners — and the adults who support them.**

![Built with Dify](https://img.shields.io/badge/Built%20with-Dify-1C64F2)
![Model](https://img.shields.io/badge/LLM-Gemini%203.5%20Flash--Lite-4285F4)
![RAG](https://img.shields.io/badge/Grounding-RAG%20(hybrid%20search)-10B981)
![DSL](https://img.shields.io/badge/Dify%20DSL-v0.5.0-6B7280)
![License](https://img.shields.io/badge/License-MIT-green)

*BIS 697X — AI for Business · Final Project · Central Michigan University · Fall 2026*

</div>

---

## 📌 The problem

Autistic and other neurodivergent students often struggle less with *content* than with *how tasks are presented*: multi-part instructions, figurative language ("piece of cake"), vague time words ("in a bit"), and unannounced schedule changes. Teachers know evidence-based fixes (task analysis, visual supports, first-then boards), but rewriting every worksheet by hand takes time they don't have, and parents rarely get a version they can use at home.

## 💡 The solution

**NeuroBridge Ed** is a role-aware generative AI workflow. A student, educator or parent pastes an assignment, reading, or a description of a schedule change, and gets back a support written **for their role**:

| Role | What they get |
|---|---|
| 🎒 **Student** | One-sentence goal, 3–6 literal numbered steps (split into parts for long tasks), and a yes/no self-check list |
| 🍎 **Educator** | Adapted student-facing steps, classroom & transition cues, the named evidence-based strategies used, and teacher review notes |
| 🏠 **Parent** | A home routine the parent can read aloud (with a first-then line), advance-notice tips, and an optional note to send the teacher |

Every output is grounded in a curated knowledge base of evidence-based practices (e.g. AFIRM modules) through retrieval-augmented generation (RAG).

> ⚠️ **Educational planning only, not clinical.** NeuroBridge Ed does not diagnose, assess behaviour, or give medical advice. Clinical questions are routed to a fixed, non-AI referral message.

---

## 🏗️ Architecture

```mermaid
flowchart LR
    A([Start<br/>role · grade band · support type · task text]) --> B{Empty Input<br/>Check}
    B -- blank --> C[Clarification LLM]
    B -- has text --> D{{Scope Gate<br/>classifier}}
    D -- Too vague --> C
    D -- Clinical / diagnostic --> E[/Boundary Message<br/>fixed template/]
    D -- Private student info --> F[/Privacy Reminder<br/>fixed template/]
    D -- Valid request --> G[(Knowledge Retrieval<br/>hybrid search, top-k 4)]
    G --> H{Role Router}
    H -- Student --> S[Student LLM]
    H -- Educator --> T[Educator LLM]
    H -- Parent --> P[Parent LLM]
    H -- Not sure --> R{{Role Classifier}}
    R --> S & T & P
    C & E & F & S & T & P --> V[Variable Aggregator] --> Z([End<br/>final_response])
```

**14 nodes · 3 decision layers · 1 shared retrieval step.** See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for a node-by-node breakdown.

### Design decisions

- **Rules before AI.** Blank input is caught by a plain if/else, so no model call is wasted on it.
- **Fixed templates for high-risk paths.** Clinical and privacy responses are template nodes, not LLM output, so they **cannot hallucinate**.
- **Ordered classification.** The Scope Gate resolves overlaps by priority: *Clinical → Private info → Too vague → Valid*. Mentioning autism in an educational request ("adapt this worksheet for an autistic student") is explicitly **valid**, and a first name alone is **not** private info.
- **Retrieve once, use three times.** Knowledge retrieval runs *before* role routing, so all three personas share one grounded context. That saves cost and keeps answers consistent.
- **Safe default.** When the role is unclear, the classifier defaults to **Educator**, because that output includes both student-facing steps *and* adult review notes.
- **Deterministic routing.** Classifiers run at `temperature: 0`; generators at `0.3` for consistent, literal text.

---

## 🛡️ Guardrails

| Risk | Mitigation |
|---|---|
| Medical/diagnostic overreach | Scope Gate → fixed Boundary Message with referral steps (pediatrician, school psych team, specialist) |
| Student privacy (FERPA-style data) | Input hint warns users; Scope Gate blocks full name + diagnosis / IEP text / IDs; Educator prompt never repeats names or diagnoses |
| Prompt injection | Every generator treats user text *only as material to adapt* and ignores embedded instructions |
| Dropped requirements | Prompts require keeping every question, criterion, quantity and due date from the original |
| Hallucinated strategies | Strategies must come from the retrieved reference; anything else is labelled "general suggestion" |
| Unclear inputs | Clarification node asks only for the missing pieces, with one example, and gives no advice yet |
| Accessibility of output | No idioms, metaphors, sarcasm or vague time words; max 6 steps per block; grade-level reading |
| API flakiness | All model nodes retry up to 5× at 5 s intervals |

---

## 🧰 Tech stack

- **[Dify](https://dify.ai)** — workflow orchestration (DSL v0.5.0, `workflow` mode)
- **Google Gemini 3.5 Flash-Lite** — classification and generation (via the `langgenius/gemini` plugin)
- **Gemini Embedding 001** — knowledge-base embeddings
- **Hybrid retrieval** — 0.7 vector + 0.3 keyword weighting, top-k 4

---

## 🚀 Getting started

1. **Install the Gemini plugin** in your Dify workspace (*Plugins → Marketplace → Gemini*) and add your Google AI API key.
2. **Import the workflow:** *Studio → Create App → Import DSL file* → choose [`workflow/NeuroBridge_Ed.yml`](workflow/NeuroBridge_Ed.yml).
3. **Rebuild the knowledge base.** Dataset IDs don't carry across workspaces. Create a knowledge base using the steps in [`docs/KNOWLEDGE_BASE.md`](docs/KNOWLEDGE_BASE.md), then select it in the **Knowledge Retrieval** node.
4. **Run it.** Choose a role, grade band and support type, paste a task, and press *Run*. Try the prompts in [`examples/sample_inputs.md`](examples/sample_inputs.md).

---

## 🧪 Testing

The workflow was checked against a matrix of routing, safety and output-quality cases: valid requests for each role, clinical questions, private-info inputs, vague requests, blank input, prompt-injection attempts and long rubrics. See [`docs/TEST_CASES.md`](docs/TEST_CASES.md).

---

## 📁 Repository structure

```
NeuroBridge-Ed/
├── README.md
├── LICENSE
├── workflow/
│   └── NeuroBridge_Ed.yml      # Dify DSL export (import this)
├── docs/
│   ├── ARCHITECTURE.md         # Node-by-node design
│   ├── KNOWLEDGE_BASE.md       # How to rebuild the RAG knowledge base
│   └── TEST_CASES.md           # Test matrix and expected routes
└── examples/
    └── sample_inputs.md        # Ready-to-paste demo inputs
```

---

## 🔭 Future work

- Visual schedule / picture-card output (image generation or icon sets)
- Text-to-speech for students who prefer listening
- Educator feedback loop to score and refine outputs
- LMS integration (Google Classroom / Canvas) to adapt assignments where they are posted

---

## 👥 Team

| Name | Contribution |
|---|---|
| **Brave Madeya** | Project concept, Dify workflow design and build |
| **Belvin Benny** | Knowledge base: source research, curation and trimming (AFIRM brief packets) |
| **Christel Bervel** | _Add contribution_ |

*Course: BIS 697X — AI for Business, Central Michigan University.*

---

## ⚖️ Disclaimer & license

NeuroBridge Ed produces **draft educational supports** for review by a teacher or caregiver. It is not a substitute for an IEP, a 504 plan, or professional evaluation. Evidence-based practice content belongs to its original authors (see `docs/KNOWLEDGE_BASE.md`).

Released under the [MIT License](LICENSE).
