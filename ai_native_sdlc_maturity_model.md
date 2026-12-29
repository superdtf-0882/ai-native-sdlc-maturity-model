# AI-Native SDLC Maturity Model — Matrix

**Version 1.6.1 — 2026-12-29** (wording, where a passage could be read two ways. "How to read this model" says when a level is reached. D8 at Level C says who reviews a middle tier; D10 says at Level B that a person's approval may cover a class of releases in advance, and in its test for Level C what such a class may not allow; D2 at Level D says how often agents read the personas. **A score in D2, D8 or D10 may move,** and one in any dimension may where it was taken from a level's description or its test alone; `CHANGELOG.md` says how. D1–D3 inherited from `shared_intelligence_layer.md` at v1.5) Previously: **Version 1.6.0 — 2026-12-28** (the model brought up to how AI-native delivery works now: stated ideals, rules read at their source, approvals earned from the record, and waiting counted apart from working. D2–D4 and D6–D13 change; D1 and D5 stand. **D8 is rewritten, and its scores against v1.5.0 or earlier are not comparable at any level;** scores in the other changed dimensions may move, and `CHANGELOG.md` says which way for each. D1–D3 inherited from `shared_intelligence_layer.md` at v1.4) Previously: **Version 1.5.0 — 2026-10-18** (D1–D3 inherited from `shared_intelligence_layer.md` at v1.3, which measures how current the intelligence is when a question arrives, not how often it is updated. **A D1, D2 or D3 score of A against v1.4.x for want of a cadence may read B against v1.5.0, and a C that rested on a feed, with no evidence that questions are answered from it as it stood, may read B;** a B reads B where each edition carries the last forward and states what changed, **and a B whose cycles each start afresh, with nothing kept for the next to build on, may read A.** D4–D13 are unchanged — see `CHANGELOG.md`.) Previously: **Version 1.4.3 — 2026-10-17** (layout only, text-neutral under STD-MODEL-PARTS v1.1: the common markers, a paragraph to a line, a basis line under D1–D3, and `sdlc_transition_states_d4_d13.md` retired, this matrix being the one home of D4–D13's transitions and verification lines. No word of any level, transition, verification or sustainment changed; scores against v1.4.2 are unaffected) Previously: **Version 1.4.2 — 2026-10-17** (the level names now have one home, `family_maturity_levels.md` (`STD-FAMILY-LEVELS` v1.0), which this release adds; this matrix carries the five names and a pointer to it, and its D1–D3 section no longer names the models the layer is shared with. No level, transition or verification changed; scores against v1.4.1 are unaffected) Previously: **Version 1.4.1 — 2026-10-16** (one citation corrected: the closing status line named the shared layer at v1.1, which this matrix has cited at v1.2 since v1.4.0. No level, transition or verification changed; scores against v1.4.0 are unaffected) Previously: **Version 1.4.0 — 2026-10-16** (D1–D3 inherited from `shared_intelligence_layer.md` at v1.2, which reads the same from every function's chair. **At D, D1 and D3 now also require that no function keeps its own version, so a D1 or D3 score of D against v1.3.x may read C against v1.4.0;** nothing below D moves, and D4–D13 are unchanged — see `CHANGELOG.md`.) Previously: **Version 1.3.1 — 2026-10-08** (one citation corrected: D1–D3 are inherited from `shared_intelligence_layer.md` at v1.1, which this matrix cited as v1.0.0. No level, transition or verification changed; scores against v1.3.0 are unaffected) Previously: **Version 1.3.0 — 2026-10-06** (D11 rewritten — every agent action attributable, least-privileged against a declared minimum, and observed — and its deferred marker removed; D1–D3 gain verification statements in `shared_intelligence_layer.md` v1.1. **D11 scores against v1.2.0 are not comparable with scores against v1.3.0** — see `CHANGELOG.md`.) Previously: **Version 1.2.0 — 2026-07-23** (D1–D3 extracted to `shared_intelligence_layer.md`, the new canonical, shared-with-PDLC source for those three dimensions; this matrix inherits them by reference. D4–D13 and the Pre-AI/Exempt mechanics are unchanged from v1.1.0 — see `CHANGELOG.md`). **No version bump 2026-07-27:** D4–D13's transition and verification notes (previously a separate companion, `sdlc_transition_states_d4_d13.md`) and the family-wide maturity-level names (Nascent/Modeled/Continuous/Integral/Telemetric) are now folded directly into this document — consolidation and presentation only, no change to any dimension's maturity content. See `CHANGELOG.md`.

This is the full A–E maturity matrix for all 13 dimensions (D1–D3 by reference, D4–D13 in full below), readable in-browser and directly usable as input to AI tools. **This markdown document is the source of truth for D4–D13** -- `ai_native_sdlc_maturity_model.xlsx` is a derived distribution rendering of it; if the two ever diverge, this document is authoritative and the spreadsheet should be regenerated. D1–D3 are sourced from `shared_intelligence_layer.md`, not this file.

For the design principles, handoff structure, research finding, and open items behind this matrix, see `README.md`. For the diagram of how these 13 dimensions hand off to each other, see `sdlc_handoff_diagram.png` / `sdlc_handoff_diagram.html`.

---

## Family maturity names

A — Nascent · B — Modeled · C — Continuous · D — Integral · E — Telemetric
Names, descriptions and the general shape: family_maturity_levels.md in github.com/superdtf-0882/ai-native-sdlc-maturity-model at v1.4.2.

---

## How to read this model

Each dimension below has a definition followed by a five-level maturity ladder (A through E). Levels describe **realistically adjacent states** -- each step up implies a roughly costable set of changes, not "more AI, more thoroughly." A given level is not inherently good or bad; it is appropriate or inappropriate for an organization's size, regulatory context, and risk tolerance (see Design Principle 3 in the working framework document).

Dimensions are independently scored -- an organization can be advanced in one dimension and nascent in another. See the working framework document for how dimensions hand off to, constrain, and converge with each other.

For D4–D13, each level is followed by the transition required to reach the next level and a verification statement -- a practical test of whether the destination state has actually been reached, not just claimed. Level E is followed by a sustainment note instead of a further transition, since there is no Level F: at the top of the ladder, the work shifts from climbing to keeping the capability from quietly regressing. D1–D3 carry their transitions, verification statements and sustainment in `shared_intelligence_layer.md`.

Every control this model describes is read by the family's guardrail rule, stated once in `guardrail_rule.md`.

Every claim this model asks an agent to make is read by the family's no-guessing rule, stated once in `no_guessing_rule.md`.

Wherever this model names a function or a team, it means the people and the agents who work in it. Where one person and several agents hold the functions between them, a level's test is read across those roles.

A level is reached when its description and the test of the step into it both hold. Level A has no step into it, and is reached on its description. A practice that has gone past what a level describes meets that description. Where a level calls something manual, or done by hand, that says what the level allows: a practice that has automated it still meets the description. Where a level keeps a decision for a person, it still needs the person.

### Pre-AI — The Threshold State

**Pre-AI** designates a dimension in which an organization has not yet adopted AI-assisted practices of any kind. It is a threshold position, not a maturity level: it sits outside the A–E scale and carries no letter.

An organization scores Pre-AI on a dimension when the activities of that dimension are performed — possibly with great discipline — using entirely pre-AI methods and tooling.

**Pre-AI is not an assessment of general SDLC maturity.** A shop with rigorous CMMI-style discipline, comprehensive CI/CD automation, and mature release engineering — but no AI tooling — scores Pre-AI on the relevant dimensions exactly as a shop with none of that discipline does. This is deliberate: the model measures AI-native maturity, and general SDLC excellence is already well measured by existing frameworks. What existing discipline determines is not the starting *level* but the transition *velocity* — see below.

**Using Pre-AI as an on-ramp.** Organizations at the beginning of an AI transformation can adopt this model directly from the threshold: Pre-AI names the starting position honestly, and Level A becomes the first milestone of adoption for any dimension, not a judgment of failure. Dimensional focus applies from the first step — an organization moves one or two dimensions from Pre-AI to A deliberately, rather than attempting broad simultaneous adoption.

**Transition velocity.** Existing engineering discipline is transferable substrate. An organization with mature automation, strong requirements traceability, or rigorous release gates will typically cross levels faster than an organization without them — the discipline transfers; the tooling changes. Assessments of Pre-AI dimensions may optionally carry a **readiness note** recording the non-AI maturity that predicts transition speed. The readiness note is narrative, not a score.

---

### Exempt — The Governed Stance

**Exempt** designates a dimension that an organization has deliberately excluded from AI adoption as a matter of governed policy. It is a stance, not a state: where Pre-AI describes a position an organization intends to move from, Exempt records a decision an organization has made and stands behind.

**An Exempt designation is valid only when it cites a governing constraint.** Acceptable constraint sources:

- **Regulatory** — a law, regulation, or supervisory requirement that prohibits or materially restricts AI use in the dimension's activities
- **Contractual** — a client, partner, or certification obligation with the same effect
- **Corporate policy** — a documented, owned internal policy decision (with named authority and review date), where the organization has weighed AI adoption and formally declined it for this dimension

An exemption without a citable constraint is not Exempt — it is Pre-AI. The citation requirement is what distinguishes a governed architectural decision from an unexamined default. Organizations practicing formal enterprise architecture will recognize this as constraint governance: the exemption is an architecture decision, recorded with its rationale, owner, and review trigger.

**Exempt dimensions and overall maturity.** An Exempt dimension is excluded from aggregate maturity calculations rather than scored as a floor value. An organization with eleven dimensions at C and two legitimately Exempt is a mature AI-native organization with a governed boundary — not a shop dragged down by two failing scores. Assessment renderings must, however, always show Exempt dimensions visibly: an exemption is part of the organization's architecture, not an omission from it.

**Exemptions are reviewable.** Every Exempt designation carries a review trigger — at minimum, re-validation when the cited constraint changes (regulation amended, contract renewed, policy revisited). A lapsed constraint converts the dimension to Pre-AI at the next assessment.

---

### Assessment values

**Legal score values per dimension:** `Pre-AI` · `A` · `B` · `C` · `D` · `E` · `Exempt(constraint-ref)`

- `Exempt` is invalid without a constraint reference. The reference points to the organization's own constraint record (in an EA OKF practice: a `constraint_or_principle` corpus ID; elsewhere: a named policy/regulation citation).
- Pre-AI dimensions may carry an optional `readiness_note` (narrative).
- Exempt dimensions carry a `review_trigger` (date or event).

---

## D1–D3. Shared Intelligence Layer

**Basis:** STD-SHARED-INTELLIGENCE v1.5, github.com/superdtf-0882/ai-native-sdlc-maturity-model/shared_intelligence_layer.md, in this repository; referenced.

D1 (Market discovery & definition), D2 (Buyer & user persona development), and D3 (Positioning & competitive intelligence) are inherited by reference from `shared_intelligence_layer.md` (`STD-SHARED-INTELLIGENCE` v1.5), this repo's own canonical source for these three dimensions. This matrix no longer maintains its own copy of D1–D3 — see that document for full definitions, transitions, and the Level E convergence rule.

Ratified 2026-07-23 following a reconciliation between this matrix's own predecessor D1–D3 text (preserved verbatim, not current authority, at `d1-d3-superseded-v1.1.0.md`) and the Shared Intelligence Layer candidate. Fourteen of fifteen maturity cells carried forward unchanged or with clarification only; one real maturity-state revision landed at D2-B (see `shared_intelligence_layer.md`'s own reconciliation record for the full disposition).

---

## D4. Requirements management (specification quality & traceability)

*The capability to author precise, testable, machine-actionable specifications with full traceability from source through delivery, such that specification quality directly gates generation quality.*

### A — Nascent

Specifications are written informally (tickets, docs) with no consistent structure, and traceability from source to delivery is manual or absent.

**Transition from A to B** — Establish a shared system of record

Move specifications out of disconnected tickets and documents into one shared system of record. Define a minimum structure for every material requirement: source, intended user or buyer context, expected behavior, acceptance conditions, supporting design material, and delivery state. Preserve the path from originating need through implementation.

**Verification:** A Product, Engineering, QA, or Release participant can locate the current requirement, its supporting evidence, and its delivery status without asking the original author.

### B — Modeled

Specifications are captured in a shared system of record with traceability from source to delivery. Relevant teams have shared access. Drawings, UX designs, wireframes, and functionality matrices are found in or linked to the system of record.

**Transition from B to C** — Make the requirement context cross-functional

Extend the shared record across Product, Engineering, QA, and Release Management. Connect relevant buyer and user personas from D2, establish ownership for changes, and preserve visible history when meaning changes. The destination is shared interpretation, not yet generation-grade precision.

**Verification:** All participating functions use the same current requirement and persona context, and a material change becomes visible to each without manual redistribution.

### C — Continuous

The shared system of record (per Level B) extends to cross-functional access -- Product, Engineering, QA, and Release Management all have shared access, and relevant user personas (per D2) are accessible to these teams within the same system.

**Transition from C to D** — Raise specifications to generation quality

Introduce the precision required for routine specifications to generate code, prototypes, or tests with minimal additional interpretation. Add explicit schemas, edge cases, constraints, testable outcomes, and unambiguous acceptance conditions. State which decisions the specification leaves to the builder, person or agent, and what the builder does on meeting one it was not given: stop and ask, or proceed and record the choice. A specification that leaves its builder to guess is not yet generation-grade, however precise the rest of it is. Generated artifacts inherit traceability from the specification automatically. The specification remains the required starting point at this level -- generating or updating a specification from a prototype or test is not yet supported; that reversal is Level E's own step, not this one's.

**Verification:** A well-formed routine specification repeatedly generates at least one downstream artifact, and that artifact remains automatically traceable to its source, and where the builder decided something the specification left open, or stopped to ask, the artifact's record shows which.

### D — Integral

Specifications are precise and testable enough to directly drive generation -- code, prototypes, and/or tests can be generated from the specification with minimal additional interpretation. The specification states which decisions are the builder's to make and what the builder does where it is silent, so nothing is settled by a guess no one sees. Traceability and shared access (per Level C) are maintained automatically as generated artifacts are produced. The reverse direction -- generating or updating a specification from a prototype or test -- is not yet supported; the specification remains the required starting point.

**Transition from D to E** — Make generation sequence-agnostic

Support the reverse direction as well as forward generation: a prototype or test may create or update the governing specification. Define conflict resolution when specification, prototype, test, and implementation imply different meanings, and preserve provenance through every update.

**Verification:** Work can begin from a specification, prototype, or test and produce a coherent, traceable artifact set without a manual translation project.

### E — Telemetric

Specifications are precise, testable, and machine-actionable with full traceability, and generation is sequence-agnostic -- code, prototypes, and tests can be generated from the specification, or the specification can be generated or updated from a prototype or test. The system doesn't care which artifact type initiates the work, though the team may choose a preferred sequence.

**Sustainment:** Continuously test artifact equivalence and conflict resolution. Sequence-agnostic generation must not permit the specification, prototype, test, and implementation to drift into parallel meanings.

---

## D5. Prototyping & the prototype-to-code boundary

*The capability to produce functional prototypes for validation, and to govern -- explicitly and consistently -- whether and how those prototypes transition into production code.*

### A — Nascent

Prototyping is ad hoc and the boundary between prototype and production code is undefined or unenforced -- prototypes may become production code by default.

**Transition from A to B** — Make the boundary explicit

Label prototypes as non-production by default and define where they may run. Establish a shared expectation that exploratory or generated code does not become production code merely because it appears to work. Name the categories of carry-forward concern that will eventually matter -- architecture, security, verification, maintainability, and data handling -- without yet evaluating any given prototype against them; that formal evaluation is Level C's own gate, not this one's.

**Verification:** A prototype cannot enter the production path accidentally or through ambiguity about its status, though no defined checklist or gate yet exists to evaluate it against.

### B — Modeled

Prototyping is common and AI-assisted, but the prototype-to-code boundary is governed only informally -- teams generally understand that prototypes need rework before production, but there is no defined process, checklist, or gate. Whether and how much rework happens depends on individual judgment and time pressure.

**Transition from B to C** — Create a formal disposition decision

Establish an explicit prototype-to-production gate. Define the evidence required to choose among rewrite, partial reuse, carry-forward, and discard-and-rebuild, including architectural fit from D6, verification coverage from D7, and security implications from D11. Record the decision and rationale.

**Verification:** Every prototype contributing code to production has a visible disposition decision against defined criteria.

### C — Continuous

A defined decision point exists between prototype and production -- prototypes are explicitly evaluated against criteria (e.g., architectural fit per D6, test coverage per D7) before any code carries forward, and the decision (rewrite, partial reuse, or discard-and-rebuild) is documented. The evaluation is manual and happens after the prototype exists.

**Transition from C to D** — Apply production criteria during prototyping

Use the Level C decision criteria while the prototype is being built rather than only afterward. Identify the prototype class in advance -- disposable learning artifact, partial-reuse candidate, or production-viable experiment -- and apply relevant architectural and verification constraints from the beginning. The carry-forward decision itself should become faster and less all-or-nothing than Level C's binary rewrite-or-discard call, since most of the evidence needed to decide is now available before the decision point rather than only after it.

**Verification:** Teams can state before construction what would make the prototype reusable, and post-prototype review rarely discovers basic production requirements for the first time. The carry-forward decision is measurably quicker to reach than at Level C, and fewer decisions land as pure discard-or-full-rewrite.

### D — Integral

The decision criteria from Level C are applied during prototyping, not only after -- prototypes are built with carry-forward viability in mind from the start (e.g., generated against the same architectural constraints per D6-D), reducing the frequency of discard-and-rebuild outcomes driven by avoidable misalignment. The prototype-to-production decision remains an explicit, governed step, but is faster and less binary than at Level C.

**Transition from D to E** — Fuse specification, prototype, and test

Produce specification, prototype, and test as one governed motion with D4-E and D7-E. Permit any of the three to initiate the work while preserving common intent, traceability, architecture, and verification. Make both carry-forward and discard low-cost outcomes.

**Verification:** A prototype can be discarded without discarding the validated understanding around it, or carried forward without reconstructing its specification and tests.

### E — Telemetric

Specification, prototype, and test are produced as a single governed motion (per D4-E / D7-E), sequence-agnostic about which artifact initiates the others. From D5's vantage: because the prototype is produced as part of this fused motion rather than as separate upfront investment, the carry-forward-vs-discard decision (per Levels C/D) is immediate and low-cost in either direction -- a prototype built purely to validate understanding can be discarded without having consumed the specification or test work, and a prototype that is viable carries forward with its specification and test already in hand. Discard-and-rebuild remains a normal, context-appropriate outcome at this level -- what changes is that the decision is no longer expensive.

**Sustainment:** Preserve the explicit disposition decision even when it becomes nearly instantaneous. Low-cost carry-forward must not turn every prototype into production code by default.

---

## D6. Architecture governance

*The capability to define, encode, and enforce architectural standards and design judgment ("taste") across a codebase as code is generated, modified, or extended by agents.*

### A — Nascent

Architectural standards exist only as tribal knowledge or informal conventions, enforced inconsistently through manual review.

**Transition from A to B** — Externalize architectural judgment

Document the architectural standards and design judgment currently held in reviewer memory. Capture recurring decisions, constraints, preferred and prohibited patterns, rationale, and reference examples. Assign ownership for maintaining the record.

**Verification:** A capable engineer or agent unfamiliar with the codebase can locate the governing standard and understand the reason behind its most important constraints.

### B — Modeled

Architectural standards are documented (style guides, architecture decision records, design docs) but enforcement remains manual -- reviewers check generated and human-written code against documentation, with consistency dependent on reviewer familiarity with the docs.

**Transition from B to C** — Encode critical architectural rules

Select the most common and consequential violations and encode them as deterministic controls: linters, structural tests, dependency rules, schema validation, or CI gates. Retain manual review for judgment that cannot yet be encoded.

**Verification:** The encoded controls prevent or flag a defined set of critical violations consistently across human- and agent-generated changes.

### C — Continuous

Core architectural rules are encoded as automated checks (linters, structural tests, CI gates) covering the most common and critical violations -- but coverage is partial, and violations outside the encoded rules still rely on manual review per Level B.

**Transition from C to D** — Make the rules usable during generation

This is a change in *when* enforcement happens, not primarily how much of it exists -- Level C's gates catch violations after code is written; Level D requires the same rules to be readable and applicable by an agent before and during generation, so violations are avoided rather than caught and sent back. Convert encoded checks into constraints agents consume as input to generation itself, not just as a check afterward. Expanding coverage where repeated manual findings reveal missing rules is worth doing alongside this shift, but it doesn't substitute for it -- comprehensive after-the-fact coverage is still Level C if agents never read the rules before generating.

Keep the architecture and its standards in one corpus built for the purpose: constantly available to every agent, easily parsable, and quickly traversable, so that reading the governing rule costs less than guessing at it. Then hold the rule that makes possible: no guessing. What a standard requires is read at its source, in the act that relies on it, and an agent whose context has been summarized or restarted reads the governing rules again before it generates, and says that it did.

**Verification:** Agents routinely produce compliant changes on the first pass because they consumed the rules before generation -- not because a larger after-the-fact gate caught fewer violations; an agent finds the rule that governs a change by traversing the corpus, not by searching prose or recalling it; and work done after a session's context was summarized or restarted states that the rules were read again.

### D — Integral

Architectural rules are encoded comprehensively enough that agents read and respect them directly during generation, not just check against them after the fact. Violations are caught and, where possible, accompanied by remediation guidance the agent can act on, reducing round-trips between generation and review. The standards live in one corpus that is constantly available, easily parsable, and quickly traversable, and agents work from it under a rule of no guessing: what a standard requires is read at its source, and read again after any loss of context.

**Transition from D to E** — Let agents propose evolution of the standard

Create a governed mechanism for agents to propose additions or changes to the encoded standard. Each proposal identifies the uncovered or obstructive pattern, supplies evidence and examples, and recommends an enforceable rule or remediation. Human architectural authority accepts, rejects, or revises the proposal.

**Verification:** Repeated novel findings or rule friction produce reviewable, versioned improvements to the standard, with a visible record of why the standard changed.

### E — Telemetric

Agents participate in evolving the encoded standard itself -- when an agent encounters a pattern not covered by existing rules, or notices a rule that has become a recurring obstacle, it proposes an addition or change to the encoded ruleset (linters, structural tests, remediation guidance) for human review. The team's architectural taste and the enforced standard co-evolve, with agents as active contributors to that evolution rather than only subjects of it.

**Sustainment:** Continuously verify that agent-proposed rules improve architectural coherence rather than merely optimizing for easier generation. Architectural taste remains a human-governed capability.

---

## D7. Test-driven development (specification-driven verification)

*The capability to couple test/specification authoring with implementation as one motion, and to scale verification coverage as generation volume scales.*

### A — Nascent

Tests exist and are written close in time to the code they cover, but are authored independently after implementation -- the test verifies what the code happens to do, rather than the code being written to satisfy a pre-specified test.

**Transition from A to B** — Move tests before implementation

Establish a test-first workflow for defined classes of work. Require expected behavior and failure conditions before code is written, while allowing the specification and tests to remain separately authored. Run each test before the change that makes it pass and keep the record of its failing: a test never seen to fail has not shown that it can.

**Verification:** For the targeted work classes, implementation begins against a pre-existing test rather than tests being written to describe completed code, and the test is on record failing before the change that makes it pass.

### B — Modeled

Tests are written before implementation (test-first) and are on record failing before the change that makes them pass, but as a separate authoring step from the specification -- a developer or agent translates the specification into tests manually, introducing a translation gap between what the specification says and what the test actually checks.

**Transition from B to C** — Derive tests directly from specifications

Define a repeatable method that converts D4 specifications into tests. Specify which requirement elements generate which test types, how unsupported or ambiguous cases are surfaced, and who reviews generated tests. Show that the generated tests can fail: break the implementation on purpose and confirm the tests catch it. State what each test covers from a measurement, not from its author's description.

**Verification:** Re-running the method against the same well-formed specification produces materially equivalent tests without routine manual reinterpretation; a deliberate break in the implementation is caught by the generated tests; and what a test is said to cover matches what it was measured to cover.

### C — Continuous

Test generation is derived directly from the specification (per D4) using a consistent, repeatable method -- the translation gap from Level B is closed for routine cases, though specification authors don't see the generated tests until after the fact. The generated tests have been shown able to fail.

**Transition from C to D** — Generate tests during specification authoring

Generate corresponding tests as the specification is written. Use them to expose missing edge cases, undefined states, contradictory acceptance conditions, and other ambiguities while meaning is still being formed.

**Verification:** Specification authors routinely revise requirements in response to test-generation feedback before implementation begins.

### D — Integral

Test generation occurs concurrently with specification authoring -- as a specification is written, corresponding tests are generated in the same step, surfacing ambiguities in the specification (e.g., undefined edge cases) at authoring time rather than later.

**Transition from D to E** — Fuse specification, test, and prototype

Combine specification authoring, test generation, and prototyping into one governed, sequence-agnostic motion with D4-E and D5-E. Ensure that verification coverage scales with generation volume rather than becoming a downstream human bottleneck.

**Verification:** Whether work begins from a specification, prototype, or test, the corresponding verification set is created or updated automatically and remains aligned.

### E — Telemetric

Test generation, specification authoring, and prototyping are a single governed motion (per D4-E / D5-E) -- verification coverage scales automatically as generation volume scales, and the system is sequence-agnostic about which artifact initiates the others.

**Sustainment:** Continuously test whether generated verification still measures intended behavior rather than merely confirming the implementation produced alongside it.

---

## D8. Code verification & review

*The capability to establish that a generated change is correct, secure, maintainable, and aligned with intent, with human and automated judgment scaled to risk: first by inspection and guardrails, then by stating what an acceptable change must show and fixing at its source whatever keeps changes from showing it. Note: review of generated code is not a substitute for execution containment (D11) -- at any D8 level, review happens on code, while execution risk (e.g., an agent running a destructive shell command) is governed by D11's sandboxing and runtime controls. The two dimensions address different surfaces and neither compensates for the other's absence.*

### A — Nascent

Every generated change is inspected line by line, by a person or an agent, regardless of risk or volume. Inspection does not scale with generation volume: as the rate of generation rises, review becomes a bottleneck or is skipped under pressure.

**Transition from A to B** — Put guardrails before review

Run linters, static analysis, secret detection, basic CI, and other repeatable checks on every change, generated or human-written, before review. Agree which failures block a change, and make them block. Keep review for correctness, design, maintainability, security judgment, and alignment with intent.

**Verification:** The checks run on every change before review, and a change that fails a check the practice has agreed must block does not reach review or merge.

### B — Modeled

Deterministic guardrails (linters, SAST, basic CI checks) run on every change before review, and what the practice has agreed must block, blocks. Review, by a person or an agent, remains the main means of judging correctness, design, and intent, and is applied uniformly regardless of risk. Investment at this level goes to guardrails, and the blocking set is usually wide.

**Transition from B to C** — Allocate review by risk, and start reading the signal

Define change-risk tiers using factors such as blast radius, data sensitivity, novelty, reversibility, architectural significance, and security consequence. Let routine low-risk changes pass on the guardrails, and route higher-risk or novel changes to people. Where the practice keeps a middle tier, it is reviewed by a person who did not write the change, or by an agent, the same one or another, in a session that did not write it. A person who asked an agent for a change did not write it. The highest tier and novel changes go to people. Record every guardrail contact and every review finding by kind. Require each change to state what was verified and how: what was run, what was only read, and what was inferred (the family's no-guessing rule). Treat a guardrail that fires often as a defect in the process that produced the change, not as proof that the guardrail works.

**Verification:** Review effort is visibly concentrated by defined risk; guardrail contacts and review findings can be counted by kind over a stated period; each change carries its statement of what was run, read, and inferred; where a middle tier is kept, it is reviewed by a person who did not write the change, or by an agent in a session that did not write it; and at least one frequently contacted guardrail has been traced to its cause.

### C — Continuous

Review is risk-tiered: routine, low-risk changes pass on the guardrails alone, while higher-risk or novel changes go to human review; where a middle tier is kept, it is reviewed by a person who did not write the change, or by an agent in a session that did not write it. Tiering criteria are defined but applied judgmentally per change. Guardrail contacts and findings are recorded by kind and read, and every change states what was verified and how. The practice still finds its defects by looking for them.

**Transition from C to D** — State the ideal, and review against it

This is the turn in the dimension, and a larger step than the others. Write down what an acceptable change must show: that it traces to its specification (D4), that its tests failed first and pass now (D7), that the standards it touches were read at source (D6), that it states what was run, read, and inferred, and whatever else the practice holds every change to. Keep the statement finite and short. Give review to a role structurally independent of the one that generated the change: a role with its own charter and its own session, which cannot land what it reviews. Independence comes from the role, not from using a different model. The reviewer checks the change against the statement by its own run, not by reading the generator's report, and confirms only what it checked. Treat each finding as a departure from the statement, trace it to where it arose (the specification, the standard, the tests, or the generation itself), and fix it there. Narrow what blocks to a floor -- a change that does not build, fails its tests of record, carries a secret, or is one D11 refuses -- and to the classes whose record shows they fire rarely and guard real harm. Route high-severity departures and high-risk changes to people.

**Verification:** The statement of an acceptable change exists, is short enough to be checked on every change, and is what the reviewer reads against; the reviewing role cannot land the changes it reviews; a reviewer's confirmation names what it ran; findings carry the upstream cause they were traced to, and at least one cause has been fixed at its source with its class of finding falling afterward; and every blocking guardrail is either on the floor or shown from the record to have earned its place.

### D — Integral

The practice has stated what an acceptable change must show, and review reads each change against that statement rather than hunting for what might be wrong. A structurally independent reviewing role, which cannot land what it reviews, checks each change by its own run and ranks departures by severity; people review high-severity departures and high-risk changes. Each departure is traced to its source and fixed there. Guardrails remain, narrowed to a floor and to those the record has earned. Investment has moved from catching defects to removing their causes.

**Transition from D to E** — Read the hits and the silence

Track confirmed and dismissed findings, escaped defects, false positives and false negatives, the accuracy of risk-tier assignments, declarations later found wrong, and first-pass yield: the share of changes that meet the statement with no departure. Use them to adjust the statement, the reviewer's instructions, the tiers, and the blocking set. Review a guardrail that never fires for removal unless it guards an irreversible act or a stated obligation, and treat one that fires often as a process defect.

**Verification:** The organization can show how observed outcomes changed the statement, a threshold, or the blocking set; first-pass yield is reported as a standing measure; and at least one guardrail has been retired, revised, or confirmed necessary on that evidence.

### E — Telemetric

The statement of an acceptable change, the independent review, and the remaining guardrails are continuously calibrated against outcomes. First-pass yield, escaped defects, declarations found wrong, and guardrails that never fire are standing inputs to the practice's priorities. A guardrail survives only while the evidence, an irreversible act, or a stated obligation keeps it, and the review system's own effectiveness is itself under ongoing verification.

**Sustainment:** Keep the independent reviewer under continuous evaluation, and keep the statement short. A review layer that is no longer calibrated becomes another unchecked generator of confidence, and a statement that grows with every incident turns back into a list of guardrails.

---

## D9. Environment management

*The capability to provision, configure, and maintain the environments (dev/QA/staging/prod, etc.) through which code moves, and the workspaces agents work in, including parity, ephemerality, self-provisioning, and cleanup. Agents' workspaces are organized so that agents can work efficiently, collisions are avoided, and traceability is strictly preserved. From Level C up, an environment includes the workspace an agent works in.*

### A — Nascent

No standard environment separation exists -- development happens against a single shared, mutable environment (or directly against production), with no consistent dev/QA/staging/prod distinction. Agents work wherever they are started, in copies shared with people or with each other, so their work can collide and cannot always be traced to the agent that did it.

**Transition from A to B** — Establish standard environment separation

Create standard environment classes such as development, QA, staging, and production, with documented purpose, access, ownership, and promotion paths. Separate development and testing from production even if provisioning remains manual. Organize agents' workspaces so that agents can work efficiently, their work does not collide, and every change stays traceable to the agent and session that made it. How that is arranged is the practice's own choice.

**Verification:** Teams no longer develop against one shared mutable environment or production by default; agents working at the same time do not overwrite one another's work, and none waits on another for a place to work. Taking turns to merge or release is not such a wait. Any change can be traced to the agent and session that made it.

### B — Modeled

Standard environments (dev/QA/staging/prod, etc.) exist but are manually provisioned and configured, with inconsistent parity between them. Agents' workspaces are organized so that agents work efficiently, collisions are avoided, and traceability is preserved, though they too are set up by hand.

**Transition from B to C** — Define environments as code

Capture infrastructure, configuration, dependencies, secrets interfaces, and policy in repeatable, versioned definitions. Eliminate known parity gaps and govern environment changes through the same change discipline as application code.

**Verification:** Rebuilding an environment from the governed definition produces a materially equivalent environment without undocumented manual configuration.

### C — Continuous

Environments are defined as code (infrastructure-as-code) with consistent, repeatable configuration -- parity between environments is reliable. Provisioning a new environment instance still requires a human-initiated process.

**Transition from C to D** — Make environments on-demand and ephemeral

Create templates and human-triggered lifecycle workflows. A pull request, command, or approved workflow provisions an isolated environment from the governed definition and tears it down predictably.

**Verification:** A team member can create and remove an isolated environment through one standard action without infrastructure-specialist intervention.

### D — Integral

Environments can be spun up and torn down on demand from templates, triggered by a human action (e.g., opening a PR, running a command). Ephemeral environments exist, but provisioning and cleanup remain human-triggered events rather than autonomous.

**Transition from D to E** — Delegate environment lifecycle to agents

Allow agents to determine when an environment is needed, select the correct governed template, provision it within policy and quota, verify readiness, and remove it when the work completes or expires. Preserve attribution, exception handling, and human oversight.

**Verification:** Routine environment lifecycle occurs without standing human maintenance, while every environment remains attributable and reconstructable.

### E — Telemetric

Environments are ephemeral and self-provisioned by agents on demand, including automated cleanup/teardown -- environment lifecycle requires no standing human maintenance.

**Sustainment:** Continuously test policy, quota, cleanup, access, and cost controls. Autonomous provisioning must remain bounded stewardship, not unmanaged infrastructure creation.

---

## D10. Release discipline

*The capability to govern how validated changes move into production -- gating, approval, rollback, compliance, and release communications -- as a compressible, on-demand cycle rather than a fixed cadence.*

### A — Nascent

Releases follow a fixed cadence (e.g., sprint boundaries) with manual gating, approval, and announcement.

**Transition from A to B** — Decouple releases from the sprint calendar

Permit validated changes to release outside fixed sprint or planning boundaries. Automate the minimum test gates required before release while retaining manual approval and communication. Ask for each approval in a form that states what the release changes and what was verified, and record the approver's decision in the approver's own words. An approval may cover one release, or a stated class of releases in advance.

**Verification:** A release can occur outside the fixed cadence when the automated tests pass and a person has approved it, or its class in advance; the ask for each approval, or the approval itself, states what the release changes and what was verified, or what the class allows and under what conditions; and the approver's own words are on record.

### B — Modeled

Releases occur more frequently than a fixed sprint cadence, and gating is partially automated (automated test suites must pass before release), but approval remains a person's, given before each release or in advance for a stated class of releases, and release communications remain manual. Each approval is asked for, or given, in a form that states what the release changes and what was verified, or what the class allows and under what conditions, and the approver's words are recorded.

**Transition from B to C** — Trigger release from validated change

Deploy from commits or changes that pass the automated gates rather than from the calendar. Automate deployment and rollback based on deterministic health checks, while keeping human oversight for policy changes and material exceptions. A qualifying change is one in a class of release the accountable person has approved in advance, under stated conditions. At this level a class is approved in advance on that person's judgment, and a change outside every such class is still approved release by release. No class approved in advance allows a release that cannot be undone, its changes to data included, or one an obligation requires a person to approve. Where several changes are ready at once, validate each against the state it will land on, not the state it was built from. A check made before another change landed counts only if it already included that change.

**Verification:** A qualifying change can reach production without a manually assembled release event, and a failed health check can restore the prior state automatically; and where two changes were ready together, the later to land shows its checks passed on the state the earlier left; and no class approved in advance allows a release that cannot be undone, its changes to data included, or one an obligation requires a person to approve.

### C — Continuous

Releases are triggered by commits passing automated gates (per D8) rather than by calendar -- deployment to production can happen multiple times per day. Rollback is automated (e.g., automatic revert on failed health check), but is treated as an exception-handling path rather than a normal part of the release pattern. Changes in a class approved in advance release without a new approval; every other change is approved one release at a time. Each change is validated against the state it lands on.

**Transition from C to D** — Make on-demand release compliant by construction

Earn standing authority from the record, and widen it. A class keeps its standing when its releases met their conditions and none needed a stop or a reversal that a person's approval would have given. A class is added when, with its releases approved one at a time, no approval stopped or changed one that met the conditions the class would carry. A class whose record stops supporting it goes back to approval release by release. The approval remains the accountable person's, dated, and revocable. Keep per-release approval for the irreversible, for what an obligation names, and for any class where it would change the outcome. Automate compliance checks, audit evidence, and rollback under governed policy. Define which conditions permit release, block release, or require a named exception. Normalize rollback as a tested primary recovery path.

**Verification:** Every release names its authority: a standing approval with its conditions, giver, and date, or an approval given for that release; each class's record, including any class carried up from Level C, shows that it earned its standing; on-demand releases carry automatically assembled compliance evidence, and rollback works as a practiced response rather than an emergency improvisation.

### D — Integral

Pre-deployment gating and rollback are automated and triggered by signal (per Levels B/C), and approval is standing by class: each class holds its standing on a record that shows per-release approval would not have changed the outcome, and classes are added or withdrawn on that evidence. Per-release approval remains for the irreversible, the obligated, and any class where it would change outcomes -- releases are on-demand and compliant by construction, with audit trail and compliance checks built into the gate itself (per D11-D). Rollback-as-primary-recovery is a normal, expected path, not an exception.

**Transition from D to E** — Extend release judgment into production

Use progressive delivery and live quality gates to decide whether a release should expand, hold, or roll back based on actual behavior. Include relevant measures such as error budgets, anomaly signals, evidence coverage, and other production-quality indicators.

**Verification:** A release can be expanded, constrained, or reversed automatically from live evidence while preserving its decision and audit trail.

### E — Telemetric

Pre-deployment gates (per Level D) are necessarily incomplete for AI-generated, non-deterministic output -- release decisions extend into production via live quality gates, using real-time performance signals (e.g., error budgets, evidence coverage) as part of the release decision itself, not only as post-release monitoring. A release can be incrementally validated and expanded, or rolled back, based on its live behavior, not only its pre-deployment checks.

**Sustainment:** Continuously recalibrate live quality gates. Production evidence should govern exposure without allowing noisy or poorly understood signals to create release instability.

---

## D11. Security & compliance

*The capability to identify, assess, and mitigate security and regulatory risk introduced at any stage of the lifecycle — including risk novel to AI-generated artifacts and agent tooling — by making every agent action attributable to an agent, a session and an initiating human, resolved to the work and the intent it serves, bounded to its authorized extent and least-privileged against a declared minimum each role documents, and observed so that departures from the minimum are read as telemetry. Refusal is reserved for what every act must carry — a named actor, an authority path, and the work it belongs to — for the irreversible, and for what an obligation names; every departure from the declared minimum is measured.*

**How this dimension relates to the governance plane.** Strata, the family's governance plane, lets a consequential act go ahead only when five conditions hold, and holds that the system admitting the act establishes them, not the actor. The conditions are stated once, on the Strata page (https://aimaturitymodels.com/strata/). D11 measures how firmly they are established for acts in the delivery system. Compare `STD-EA-MM` D7. The same floor holds for a person acting in the delivery system as for an agent. A practice that has not adopted Strata can read this dimension as written.

### A — Nascent

Agents act anonymously, with no declared extent and no declared minimum. Agent activity is indistinguishable from the human operating it; what an agent may do is whatever that human may do; nothing records what an agent did that it should not have. Failure is discovered after the fact, if at all, by someone looking.

**Transition from A to B** — Name and identify every actor

Give each agent session an identity distinct from the human — a per-agent or per-session credential, or a required provenance mark carried in the change path — and require it on every material action: commits, deploys, publications, external calls. Check it — by review, by a stated convention, or by a hook that warns — so that an unattributed change is seen and attributed before anything relies on it. Scan generated artifacts deterministically (SAST, secret detection) regardless of origin, and read what the scan reports.

**Verification:** Every material agent action can be traced to a specific agent, session and initiating human; an unattributed change is caught and attributed before it is relied on; a scan runs on every generated artifact and its findings are read.

### B — Modeled

Every material agent action is attributable, and attribution is checked by a person or a convention rather than enforced by a gate. Generated artifacts are scanned deterministically and the findings are read. No minimum is yet declared: an agent's authorized extent is whatever the human's is, now with a name on it, and nothing reads how far from a minimum the agent's actions range.

**Transition from B to C** — Make the floor structural, declare the minimum, and read the departures

Make the floor a gate: an unattributed change, an act with no authority path, an act that names no work or whose work resolves to no intent, and a pushed secret are refused rather than caught. The system that admits the act establishes each of these, not the actor: a mark an agent writes about itself, or an approval it reports having received, is a claim until the admitting system has established it. Then, for each agent role, establish and document the minimum set of actions it needs — least privilege as a stated ideal, not a wall inferred from imagined failures. Install pre-execution observation that classifies every action against the declared minimum and logs each departure by kind — would-refuse, would-ask — without refusing it, except for two classes the practice documents with their sources and denies outright: the irreversible (destruction of pushed history, repositories or releases; exfiltration of secrets; whatever else the practice can show cannot be undone) and the obligated (what a regulator, a contract or a named policy forbids, reversible or not). Calibrate the observation against the practice's real past actions before it runs, so that the minimum is drawn where the work is rather than where fear is. Read the departure log at a stated cadence.

**Verification:** The floor refuses — an unattributed change does not land, an act that resolves to no work and intent does not land, and a secret does not leave the repository; identity and authority are established by the admitting system and not taken from the actor's own statement; each role's authorized extent and declared minimum are documented, current, and available to the role that works under it and to anyone assessing it; every departure is logged with its kind; the log is read on its cadence; a minimum contacted often has been revised or the process behind the contact fixed; the irreversible and obligated classes are denied, each documented with its source; and the observation point's reach has been established by attempt, not inferred from its configuration.

### C — Continuous

Each role's authorized extent and declared minimum are documented and current. The floor — a named actor, an authority path, work that resolves to an intent, no secret leaving the repository — is established by the admitting system and refused by a gate rather than checked by a person. Departures from the minimum are observed continuously and read each cycle; beyond the floor, only the irreversible and obligated classes are refused. Agent tooling — skills, plugins, MCP servers — is inventoried as part of the authorized extent. Shared memory and context carry provenance. The practice knows, from counts, which bounds are contacted and which never are, and treats a frequently contacted minimum as a process defect rather than a security success.

**Transition from C to D** — Earn the refusals, mediate them at runtime, and declare what is not mediated

Move a departure class from logged to refused only when its log shows the refusal would fire rarely and the harm is real; keep a named, logged exception path for every refusal. Mediate the floor and the refused classes at the point of action — least-privilege scoping and runtime authorization bound each action as it happens, checking authority when the act happens, so that one withdrawn since the work was planned is not used, with the ability to constrain or terminate an agent while it acts — and make them non-bypassable by an individual except through that path. Require every observation and refusal point to declare the paths by which it can be crossed, or to assert that none exist. Assemble audit evidence from the logs rather than by hand. Scan the tooling inventory as supply-chain surface, and monitor shared memory and context actively for injected, poisoned or anomalous content, not only for provenance.

**Verification:** Every refusal and every exception identifies its authority, rationale, scope and duration; the set of refused classes can be shown to derive from the departure log; unsafe behavior can be constrained or terminated while it is occurring, and an individual cannot silently bypass the floor or a refused class; an authority withdrawn after the work was planned is not used when the act is attempted; every observation and refusal point declares the paths by which it can be crossed, or asserts that none exist; an active context-integrity threat is detected while active; audit evidence assembles itself; and the runtime enforcement has been exercised, not only documented.

### D — Integral

Refusals are earned from telemetry and mediated at the point of action: least-privilege scoping and runtime authorization bound each action as it happens, so a withdrawn authority is not used, a kill switch exists and is exercised, and the floor and the refused classes are non-bypassable except by logged exception. Every observation and refusal point states what it does not mediate. Audit evidence is generated from the logs. Agent tooling is inventoried and scanned as supply-chain surface, and shared context is actively monitored. The extent, the minimum, the log and the exception record are one auditable system.

**Transition from D to E** — Instrument the hits and the silence

Connect refusals, exceptions and departures to a continuous loop that reads both where bounds were hit and where they never were. A refusal that is never contacted is reviewed for removal unless it guards an irreversible act or a stated obligation; a minimum contacted often is a process defect to fix, not a security success. Feed what the loop finds into the practice's priorities, so that bounds and process are revised on evidence.

**Verification:** The loop reports both bounds that were hit and controls that never fired, and at least one refusal or minimum has been retired, revised or confirmed necessary on that evidence.

### E — Telemetric

Policy is enforced at the point of action and read as telemetry in the same motion. The departure log, the refusals and the controls that never fire are a standing input to the practice's priorities, so that bounds and process co-evolve with the agents that work under them, and a refusal survives only while the evidence, an irreversible act or a stated obligation keeps it.

**Sustainment:** Exercise the kill switch, the exception path, the context-integrity controls and each role's extent and minimum regularly, and keep reading the departure log. A refusal never contacted is reviewed for removal unless it guards an irreversible act or a stated obligation; a minimum contacted often is a process defect, not a security success. Runtime enforcement that is not tested is only documented intent.

---

## D12. Instrumentation & observability

*The capability to monitor, trace, and evaluate system behavior in production, and to structure organizational knowledge (decisions, plans, metrics) for equal consumption by humans and agents, closing the loop back to upstream dimensions. If AI is only used to generate deterministic artifacts (e.g., code, tests, IaC) and is not in the runtime decision path, production observability requirements stay primarily classical; AI-specific tracing/evaluation applies at build time.*

### A — Nascent

Monitoring covers infrastructure/application metrics; organizational knowledge (decisions, plans, metrics) lives in human-readable formats not structured for agent consumption.

**Transition from A to B** — Retain build-time generation traces

Capture enough of D4–D8 generation activity to investigate why a deterministic artifact was produced: agent or model identity, relevant inputs and outputs, timing, tool activity, and artifact lineage. Begin with workflows where failure is frequent or consequential. Record decisions and plans where an agent can read them, not only where people can.

**Verification:** When generated output fails, the team can inspect the relevant generation record instead of relying on memory or recreating the session, and an agent asked about a current decision or plan can read it from the record.

### B — Modeled

Build-time generation steps (D4-D8) leave a trace of agent reasoning (e.g., logs of prompts and outputs), kept ad hoc or kept in full, but it is not yet used for evaluation -- traces are read when something goes wrong, one incident at a time, and no recurring pattern is drawn from them. Decisions and plans are recorded where an agent can read them, though as documents rather than as structured records.

**Transition from B to C** — Turn traces into systematic evaluation

Standardize retention and use traces to identify recurring failure patterns rather than merely debug isolated incidents. Define failure categories, quality measures, and review practices, and feed findings back into specification, generation, architecture, testing, and review. Give the record of decisions and plans a structure an agent can traverse: each entry typed and linked to what it bears on, so that an agent reaches what it needs without reading everything.

**Verification:** Repeated generation failures produce measurable upstream changes, and the organization can show the pattern that justified each change, and an agent reaches the decision or plan that governs a piece of work by following the record's links, not by searching prose.

### C — Continuous

Build-time tracing (per Level B) is systematic and feeds evaluation -- generation-step traces are retained and used to diagnose recurring failure patterns in D4-D8's output (e.g., why D8's review keeps flagging the same kind of issue from generation), as a continuous practice rather than per-incident debugging. Decisions and plans are typed and linked, so an agent traverses to what it needs.

**Transition from C to D** — Identify and observe runtime non-determinism

Classify every place where AI participates in runtime decisions within the delivery system, such as environment provisioning, release gating, or rollback. Instrument and evaluate those surfaces separately from build-time generation, and distinguish them from any AI behavior inside the shipped product. Make the record what an agent orients from. At the start of a session, and after any loss of context, an agent establishes the current state from the record and not from memory, under the family's no-guessing rule. Test this with questions about the current state that have known answers, put to an agent given only the record.

**Verification:** The organization can enumerate its build-time, delivery-runtime, and product-runtime AI surfaces and show the tracing and evaluation applied to each, and an agent given only the record answers a set of questions about the current state correctly, at the start of a session and after its context has been summarized or restarted.

### D — Integral

The organization has identified where, if anywhere, AI participates in its own delivery system's runtime decisions (e.g., D9-E's self-provisioning, D10-E's live release gating) and applies runtime tracing and evaluation there, distinct from and in addition to the build-time tracing per Level C. If the shipped product also has AI in its runtime path, that is recognized as a separate observability surface from the delivery system's own. Agents orient from the record at the start of a session and after losing context, and the practice tests that they can.

**Transition from D to E** — Make observability directly usable by humans and agents

Expose build-time traces, delivery-runtime traces, production telemetry, decisions, and plans through governed structures available to both humans and agents. Connect observed behavior back to upstream dimensions, including the Shared Intelligence Layer.

**Verification:** A material production or delivery signal can be traced to the relevant upstream decision and enter the governed feedback path without manual evidence reconstruction.

### E — Telemetric

Build-time generation traces (per C), delivery-system runtime traces (per D), and production telemetry are equally and directly accessible to agents alongside humans, and observability data feeds back into upstream dimensions (e.g., D1) as part of a closed loop. The organization continuously re-evaluates where non-determinism lives in its delivery system as D1-D11 mature, rather than treating the answer from Level D as fixed.

**Sustainment:** Continuously reassess where non-determinism lives as the delivery system evolves. Observability architecture must change when AI crosses a new build-time, delivery-runtime, or product-runtime boundary.

---

## D13. Feedback loop velocity

*The end-to-end cycle time from signal (market, user, incident, failure) to shipped response, as a property of the whole system rather than any individual stage.*

### A — Nascent

End-to-end cycle time from signal (market, user, incident) to shipped response is unmeasured and dominated by handoffs between disconnected stages/teams.

**Transition from A to B** — Make the end-to-end cycle measurable

Define the start and end points of the response cycle and measure them retrospectively for major releases, incidents, failures, or market responses. Preserve timestamps and handoffs well enough to reconstruct elapsed time.

**Verification:** The organization can calculate how long a completed response took from originating signal to shipped change and identify the major handoffs involved.

### B — Modeled

Cycle time is measured retrospectively for major releases or incidents (e.g., post-mortems calculate how long the response took), but isn't tracked continuously and isn't used to identify which handoff in the chain is the bottleneck.

**Transition from B to C** — Measure continuously by stage and handoff

Instrument the full cycle across D1–D12 and establish a standing view of cycle time by stage and handoff. Use consistent definitions so the organization can identify which current handoff dominates total elapsed time. Separate the time work is being done from the time it waits, and count the waits by kind: on a person's decision, on an answer, on a review, on a turn. Where generation takes minutes, the cycle is mostly waiting, and a view by stage alone will look for the constraint in the wrong place.

**Verification:** At any point, the organization can name the dominant contributor to end-to-end cycle time using current evidence rather than retrospective opinion, and can say how much of the cycle was work and how much was waiting, with the waits counted by kind.

### C — Continuous

Cycle time is tracked continuously as a standing metric, broken down by stage and handoff (per the D1-D3 -> fused D4/D5/D7 -> D6/D8 -> D9/D10 chain) -- the organization can identify which handoff currently dominates total cycle time, though addressing it requires separate prioritization and planning work. Working time is separated from waiting time, and waits are counted by kind.

**Transition from C to D** — Treat bottleneck removal as normal priority work

When D13 identifies the dominant delay, treat the relevant dimension's next maturity step as comparable to feature work. Assign ownership, investment, and an expected cycle-time effect, then verify whether the bottleneck moved or merely changed form.

**Verification:** At least one identified handoff constraint has been funded and improved through the normal prioritization system with before-and-after evidence.

### D — Integral

Improving cycle time is a routine input to prioritization across D1-D12 -- when D13's measurement identifies a dominant bottleneck, closing it via the relevant dimension's next maturity step is treated as comparable in priority to feature work, not a separate platform initiative competing for attention.

**Transition from D to E** — Compress the complete closed loop

Optimize the full cycle rather than isolated stages. Ensure a market, user, incident, failure, or outcome signal can be observed, interpreted, returned to the appropriate upstream model or intent, reprioritized through proper authority, delivered, and observed again. Repeatedly remove whichever handoff currently dominates.

**Verification:** The organization demonstrates repeated governed signal-to-response cycles operating on a days-not-months cadence, including upstream reconsideration where warranted.

### E — Telemetric

End-to-end cycle time is short enough to be a competitive differentiator, operating on a days, not months, cadence -- achieved not by any single dimension but by D12-E's closed loop keeping every stage's transit time visible and D13-D's prioritization continuously compressing whichever handoff currently dominates.

**Sustainment:** Protect quality, evidence, authority, and intent while compressing time. The loop is not mature if speed is achieved by bypassing the very gates that make the response trustworthy.

---

## Cross-dimension boundaries

These checks exist because a dimension reaching a high level can look, from a distance, like it has absorbed a neighboring dimension's job. It hasn't -- each pairing below names the boundary explicitly so that maturity in one dimension is never mistaken for coverage of another's.

### D4 / D5 / D7

- D4 governs specification quality and traceability.
- D5 governs the prototype-to-production disposition.
- D7 governs verification derived from intended behavior.
- Their Level E convergence is one governed motion, not the disappearance of their distinct concerns.

### D6 / D8

- D6 prevents and remediates architectural nonconformance.
- D8 evaluates broader correctness, security, maintainability, performance, and alignment with intent.
- Encoded architecture rules do not eliminate the need for risk-tiered review.

### D6 / D11

- D6 governs what an agent may build.
- D11 governs what an agent may do.
- A documented minimum is not an architectural rule, and an encoded architecture does not bound execution.

### D6 / D12

- D6 holds the standards: the rules an architecture must meet, kept in one corpus and read at their source.
- D12 holds the decisions and plans: what was decided, what is planned, and the state an agent orients from.
- One corpus may hold both. Standards an agent can traverse do not show that decisions can be, and the reverse.

### D7 / D8

- D7 produces the tests and shows they can fail.
- D8 checks that a change arrives with them: failing first, passing now.

### D8 / D11

- D8 reviews code and artifacts.
- D11 attributes, bounds and observes agent execution, and refuses what lacks the floor, the irreversible and the obligated.
- Strong code review does not make unrestricted agent execution safe.

### D8 / D12

- D8 emits the findings and the guardrail contacts.
- D12 keeps and evaluates them with every other trace.
- A read finding log is D8 at C, not D12 at C.

### D9 / D10

- D9 supplies the environments through which code moves.
- D10 governs whether and how validated changes advance into production.
- Self-provisioning environments do not imply autonomous release authority.

### D9 / D11

- D9 organizes where an agent works.
- D11 bounds what the agent may do there.
- A well-organized workspace does not limit an agent's actions, and a bounded agent can still collide with another.

### D11 / D12

- D11 emits the departure log.
- D12 keeps and evaluates it with every other trace.
- A read departure log is D11 at C, not D12 at C.

### D12 / D13

- D12 supplies the evidence of the feedback return.
- D13 measures and compresses the time required for that evidence to change understanding, priority, and shipped behavior.

**D12 makes the loop observable. D13 makes the loop competitive.**

---

*Status: D4-D13 locked baseline, all A-E, now with inline transition and verification notes for every step and Level E sustainment guidance (folded in from `sdlc_transition_states_d4_d13.md` v0.2, 2026-07-27 -- see `CHANGELOG.md`). D11 was rewritten in v1.3.0 (2026-10-06) from the practice's own record and is no longer marked deferred; D11 scores against the v1.2.0 ladder are not comparable with scores against this one (see `CHANGELOG.md`). D8 was rewritten in v1.6.0 (2026-12-28), and its scores against earlier versions are not comparable either. D1-D3 inherited by reference from `shared_intelligence_layer.md` (STD-SHARED-INTELLIGENCE v1.5 as of 2026-12-29), which carries its own transition notes and verification statements inline -- see that document's own status. Family-wide maturity-level names (Nascent/Modeled/Continuous/Integral/Telemetric) applied throughout as of 2026-07-27. See `README.md` for open items, flagged candidate "lumpy" transitions, and known areas expected to evolve.*