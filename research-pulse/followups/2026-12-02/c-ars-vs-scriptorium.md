# C. ARS vs Scriptorium (arXiv 2611.39546)

Basis: the Scriptorium paper (Nguyen & Bagci, Northwestern, 29 Nov 2026), read partially through alphaXiv, and ARS as documented in `.claude/CLAUDE.md` (v3.13). **I have not inspected Scriptorium's code**, so any "No" or "unclear" below may be a gap in the paper rather than in the tool.

## What each one is
- **Scriptorium** is a repository-to-paper writer. It takes a code and results repository and produces a compiled, venue-formatted paper. It uses 30 agents in 9 teams (discovery, literature, venue study, story, visuals, writing, checking, review, finishing) and checks every hand-off in code. It runs on Claude Code under a subscription. Its release run took 93 agent sessions, 2.6M output tokens and 130 minutes of wall-clock time.
- **ARS** is a full research pipeline: research → write → integrity gate → peer review → revise → re-review → final integrity → finalise. Verification gates and policy layers are first-class parts of it.

## Feature comparison
| Capability | Scriptorium | ARS | Note |
|---|---|---|---|
| Reference existence lookup | Yes: OpenAlex, Crossref, arXiv | Yes: **4 indexes** (Semantic Scholar, OpenAlex, Crossref, arXiv), with k-of-4 triangulation | ARS adds Semantic Scholar and graded contamination signals. |
| Citing sentence checked against the source | Yes: a citation auditor reads each citing sentence. All 5 planted miscitations flagged. | Yes: L3 three-layer emission with quote, page or section anchors, plus #213 sub-claim decomposition | Neither has a published precision or recall figure on an external benchmark yet. VeriCite and CiteAudit could supply one. |
| Numbers recomputed from data | **Yes. All 107 tagged numbers recompute.** | Partial: experiment provenance intake and claim-to-experiment alignment (#260). ARS never runs experiments. | **Scriptorium is ahead here.** Its "recompute" approach (also used by PaperAnchor 2611.39561) is worth borrowing. |
| Claim ledger and overclaim limits | Yes: the ledger lists the study's untested limits, and code rejects sentences that widen them | Partly: claim faithfulness, the Figure/Table Fidelity Gate (#261) and pattern protection | Its "limits list" is a cheap, concrete idea for ARS. |
| Figure and page inspection at print size | Yes | VLM figure verification (optional) | Comparable. |
| Venue style learning | Yes: reads the venue's last 2 years of proceedings | Format-convert and disclosure modes | Scriptorium is stronger on narrative fit to a venue. |
| **Hard policy gate (opt-in strict blocking)** | Not described | **Yes**: `terminal_policies`, `citation_existence: strict`, HIGH-BLOCK | ARS differentiator. |
| **Persistent verification cache + standalone verifier CLI** | Not described | Yes (`verify_passport.py`, SQLite cache) | ARS differentiator. Usable outside a writing run. |
| **Multi-perspective peer review + revision loop** | One review team | 5 reviewers, optional cross-model Devil's Advocate, calibration mode, up to 2 re-review loops | ARS differentiator. |
| **Upstream research** (Socratic RQ framing, systematic review/PRISMA) | Literature search only | Yes: deep-research with 13 agents | ARS differentiator. |
| **Compliance and disclosure** (PRISMA-trAIce, RAISE, venue AI statements) | AI-assistance disclosure | Yes | ARS differentiator. |
| **Collaboration-depth / anti-sycophancy** | No | Yes | ARS differentiator. |
| Starting input | A finished repository | A research question, drafts or materials | They serve different starting points. |

## Positioning
1. **Do not claim novelty** for "agents check citations against sources" or "multi-index lookup". Scriptorium (and others) now do both.
2. **Claim instead:** the *policy-gated* verification layer, the full research-to-publication pipeline, the cross-model review loop, and compliance. Scriptorium describes none of these.
3. **Borrow:** (a) recomputing numbers from raw results; (b) a "limits of scope" list in the claim ledger.
4. **Prove it:** run the ARS L3 anchor layer on **VeriCite (2611.38957)** and **CiteAudit (2602.23452)** before making any public precision claim. That number would set ARS apart, because Scriptorium reports only planted-defect recall (5 of 5).
5. **Possible integration rather than competition:** ARS's `verify_passport.py` gate could run as an independent check on Scriptorium output. That is a natural demo for "verification for agent-written papers".
