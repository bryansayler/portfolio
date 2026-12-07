# Bryan Sayler | Quirk: Proof, Methods, and Frameworks for Human-Directed AI Production

**Human creative direction · AI implementation · Production evaluation**

Quirk is an independent body of work exploring how people can direct AI-assisted creative and technical production without surrendering authorship, judgment, or decision authority. This portfolio focuses on production methods, demonstrated behavior, and the limits of the evidence rather than the volume of generated media.

The projects below are selected case studies, not claims of commercial deployment, client outcomes, or independently audited performance. The underlying project records are retained privately; this public edition contains sanitized summaries and does not expose private source links, unpublished creative material, or collaborator information.

## Selected work

| Case study | Competency demonstrated | Evidence status |
| --- | --- | --- |
| 01 — Repairing agent-generated evidence | Agent orchestration, CI validation, governance | Merged technical correction; local and hosted checks recorded |
| 02 — Creative direction that survives a handoff | Creative control, reusable instructions, evaluation | Observed written handoff; performance untested |
| 03 — Making creative assets portable | Integrity, versioning, interoperability | Partial transfer verified; second-host roundtrip blocked |
| 04 — Designing an evaluation people can play | Interaction design, motion, evaluation design | Implemented browser prototype; human trial not established |

**Evidence-status terms.** *Merged*: a change was accepted into its repository, with recorded checks. *Observed*: behavior was seen in a recorded trial, without comparative testing. *Partial*: some steps were verified and others were blocked or not attempted. *Implemented*: an artifact exists and runs, but its effect on people has not been measured.

## 01 — Repairing agent-generated evidence

*October 4–5, 2026 · Agent engineering and evidence integrity*

**Problem.** An automated review found that a historical verification receipt was being evaluated against the wrong change range. A green result associated with a different revision would not establish that the current change was safe to advance. Two material hashes in a provenance fixture also needed correction.

**Human and agent roles.** The project owner's account issued an explicit instruction to repair evidence bindings and later recorded review approvals. AI coding and review agents participated in implementation and assessment. The account also posted a detailed reconciliation of the original failure, historical verification and fresh checks; the account attribution does not by itself establish who composed every line or implemented every change.

**Production method.** Preserve the historical receipt rather than rewriting it. Separate the current correction into its own evidence record. Reconcile the change-range context, verify exact fixture bytes and rerun the unchanged pinned validation policy against the resulting revision.

**Recorded outcomes.**

- 49 focused tests and 36 of 36 conformance fixtures passed at the tested revision.
- 235 repository tests passed locally.
- All 11 evidence receipts passed covered-diff enforcement.
- Three hosted verification workflows succeeded at the tested revision.
- The correction merged on October 5. Sixteen existing candidate-admission holds remained unresolved.

**Production improvement.** The original range-specific validation failure was reproduced, explained and superseded by passing validation in the corrected change-range context. The existing evidence-binding policy was preserved; historical and current claims were separated. This is a demonstrated engineering correction, not a measured productivity increase or a claim that every prior defect was eliminated.

**Boundary.** A merged correction did not grant runtime authority, approve a deployment or establish admission. The path-filtered skill-conformance workflow did not run in hosted CI; its recorded verification was local.

*Evidence record: October 4–5 pull-request discussion, reviewed revision, merge metadata and recorded CI results. Repository records remain access-controlled.*

## 02 — Creative direction that survives a handoff

*December 5, 2026 · Music production and reusable creative skills*

**Problem.** A second writer needed to invent a genuinely different setup while preserving an artist's selected hook and a precisely positioned silence cue. Merely asking a model to imitate a style would not test whether the creative decision survived delegation.

**Human direction.** The artist selected the protected wording and arrangement. The handoff deliberately left the narrator, setting and interpretation open to the receiving writer.

**Production method.** Package the brief as a reusable instruction, then give a fresh AI writing thread only that handoff. Evaluate the resulting text for an original setup, verbatim protected lines, correct ordering and the required cue. Challenge the evaluator using altered wording and missing or substituted silence cues.

**Recorded outcomes.** One returned draft introduced a new narrative perspective. Both protected hook lines were preserved in order, and the one-beat full-band silence instruction appeared in the correct location. Deliberate mutations to the protected lines and silence cue failed their corresponding checks.

A related skill-evaluation design review recorded eight matching archived output digests and four passing local ledger regression tests covering repeated or missing receipts, disagreement, mismatches and changed archive bytes.

**Production improvement.** The experiment demonstrates a constrained handoff with creative freedom inside explicitly protected boundaries. It provides a repeatable review method instead of relying entirely on subjective impressions.

**Boundary.** The sample is one AI-written handoff, not a comparative study of writers. Actual performed silence, musical quality, acceptance by the artist, unassisted human transfer and time savings were not established. The related ledger checks do not establish successful product delivery.

*Evidence records: BryMinn Lyric Handoff Trial 01 and Quirk Skill Creator design verification, December 5.*

## 03 — Making creative assets portable without losing their identity

*October 14, 2026 · Asset interoperability and provenance*

**Problem.** Creative work should not become inseparable from the particular application or agent that produced it. A transfer must retain its source identity, protected decisions and revision boundaries, not merely its visual or textual appearance.

**Production method.** Reuse an existing exchange record and portable archive. Retrieve the shared-location files, compare them against the retained package, validate payload digests and preserve the original revision and approval state.

**Recorded outcomes.** Five retrieved files were byte-identical to their counterparts in the retained archive. Four payload digests matched. The existing transfer identity, source revision and protected decisions survived retrieval.

**Boundary and failure recovery.** Authentication to the second AI host was not completed. No second-host revision was produced or returned. Live conflict handling and a complete cross-provider roundtrip remain unverified. The original record was not advanced, and absent approval stayed absent.

**Production improvement.** A bounded integrity and retrieval result establishes that the selected source package is recoverable. It does not establish universal asset interoperability or cross-provider execution.

*Evidence record: Roundtrip 01 interoperability receipt, October 14.*

## 04 — Designing an evaluation people can play

*December 2026 · Receipt Showdown, browser-based evaluation prototype*

**Problem.** People may accept official-looking verification evidence without checking whether it applies to the specific revision under review. The interface itself can help or hinder good judgment.

**Production method.** Build a local browser prototype with four synthetic cases. Compare two evidence placements using alternating A-first and B-first sequences. Ask participants to decide whether a case should advance to review or be held, then identify the exact evidence. Keep correctness, incorrect advances, unnecessary holds, evidence openings and source identification separate.

The second interface revision includes staged result reveals, responsive layout rules, reduced-motion handling and a local export of individual decisions. Its implementation separates motion and presentation from the scoring rules.

**Demonstrated artifact.** The browser prototype implements the case fixtures, revision comparison, scoring, recap and local export. Its source identifies the cases as synthetic and assigns no live execution authority.

**Boundary.** This is an implemented experimental instrument, not evidence that one interface outperforms the other. Human playtest results, learning transfer, animation quality comparisons and measured production savings are not established.

*Evidence record: Receipt Showdown v1 and v2 browser artifacts, December 2026.*

## Next evidence: animation consistency and production efficiency

Quirk's creative production standards distinguish sources, editable masters, derivatives, runtime assets and evidence. Runtime asset requirements include stable identity, format, dimensions, provenance, intended use and acceptance criteria. Animation adds frame count, duration, pivot, intended scale and required states.

These are documented requirements, not demonstrated animation consistency. The next case study should use a rights-cleared character, an approved reference and two matched production workflows. Capture the original and revised animation strips, imported engine playback, and the acceptance checks.

| Measure | Proposed evaluation |
| --- | --- |
| Character consistency | Blind review of identifying features across matched frames; record failures and disagreements |
| Animation stability | Measure pivot drift, scale variation, clipping and visible unwanted frame-to-frame changes |
| Runtime interoperability | Import the same approved asset into two specified consumers and record format, dimensions and playback behavior |
| Production efficiency | Compare active human minutes, rework cycles, rejected assets and cost per accepted deliverable for the same brief |
| Creative authority | Record which choices were human-selected, which were delegated and whether protected choices survived |

No improvement percentage is reported until comparable runs have been executed with a recorded denominator, starting state and acceptance standard.

## Methodologies

- **Preserve history:** keep historical records intact and record corrections separately (01).
- **Bind evidence to a revision:** a result counts only for the exact revision it was produced against (01, 03).
- **Protect decisions, free the rest:** fix the human-selected elements and leave the remainder open to the delegate (02).
- **Challenge the evaluator:** mutate protected inputs to confirm the checks fail when they should (02).
- **Report boundaries:** state what was not established alongside what was (01-04).

## Frameworks

| Framework | Applied in |
| --- | --- |
| Evidence-binding validation with an unchanged pinned policy | 01 |
| Constrained handoff with protected boundaries | 02 |
| Byte and digest integrity check on a portable archive | 03 |
| Counterbalanced A/B evaluation with separated metrics | 04 |

## Improvement playbook: 11 strategies

These are working practices drawn from the case studies, not measured results. Each is meant to be run as a loop: change one thing, check it against stated criteria, keep or revert, and record the outcome.

| # | Strategy | Type | Loop |
| --- | --- | --- | --- |
| 1 | **Write the acceptance check before the prompt** | Strategy | Define pass/fail criteria, then prompt, then score, then revise the prompt only. |
| 2 | **Change one variable per iteration** | Tip | Edit one instruction, one input, or one constraint at a time so any change in output has one cause. |
| 3 | **Protect-and-free briefs** | Strategy | List the verbatim or fixed elements, then name what the delegate may invent. Re-check the fixed list each round (02). |
| 4 | **Fresh-thread handoff test** | Loop | Give a new agent only the handoff. If it fails, the missing context goes into the handoff, not the chat. |
| 5 | **Mutation testing of evaluators** | Loop | Deliberately break protected content and confirm the check fails. A check that cannot fail proves nothing (02). |
| 6 | **Structured prompt feedback** | Prompt feedback | Give feedback as: kept / wrong / missing / next constraint. Avoid "make it better". |
| 7 | **Evidence-to-revision binding** | Strategy | Record the revision, command and result together. Re-run after any change (01). |
| 8 | **Supersede, never rewrite** | Tip | Add a correcting record that points at the old one and leave the original intact (01). |
| 9 | **Digest-verified transfers** | Tip | Compare bytes or hashes after every handoff between tools (03). |
| 10 | **Counterbalanced comparisons** | Loop | Alternate A-first and B-first when comparing two versions, and score outcomes separately (04). |
| 11 | **Boundary log** | Loop | After each cycle, write down what was not established, and carry open items into the next cycle. |

### One iteration

1. State the goal and the acceptance check.
2. Make one change.
3. Run the check and record the result with its revision.
4. Give structured feedback (kept / wrong / missing / next).
5. Keep or revert, then update the boundary log.

## How I approach AI-assisted production

- Preserve the distinction between creative direction, implementation, evaluation and approval.
- Make reusable skills small enough to test and hand off.
- Keep source material and evidence version-bound and recoverable.
- Retain failures and negative results; do not substitute impressive presentation for demonstrated capability.
- Measure the effect on the human workflow, not merely the amount of generated output.

*Public portfolio edition: December 7, 2026. Case-study descriptions are based on retained project records, not a new rerun of the historical tests. Detailed evidence is available only through appropriately authorized review.*
