# Changelog — AI-Native SDLC Maturity Model

All notable changes to the model are documented here. The model is a living document by design (Design Principle 10); this file is where its evolution is visible at a glance. Feedback and its disposition are tracked separately in `feedback_log.md`.

## v1.6.1 — 2026-12-29

**A wording release: it mends passages that could be read a second way.** Two AI agents scored one sample practice against v1.6.0, one with the scoring rules and one without. They gave the same level on every changed dimension, and found places where the words could be read otherwise. Four more scored drafts of this release, one after another. The first three found more, and each time the draft was mended. The fourth gave the level expected on all 23 items it scored. The words were approved by David Facer on 12/28/2026 ("Yes, I approve the SDLC words, start the build", and for what the trials then changed, "Yes, I approve the SDLC page and both PDLC choices"). They were drafted by DT2, and DTOG read an earlier draft. The scoring rules that match, `SPEC-D6-SCORE` v1.8 in the practice's own repository, were ratified before the release ("Ratify the SDLC scoring rules, version 1.8, as CC's 1687 brief gives them, in DT2's later draft, in place of the line I signed on CC's 1682 brief, to take the place of version 1.7 when the model's small release is out and before any run, which serves my intent to maintain theory and evidence as parallel, coupled efforts -- David Facer 12/28/2026").

| Passage | A score taken against v1.6.0 may move |
|---|---|
| D8, Level C, its test and the step to it | A B may read C where it was held there only because an agent reviews a middle tier, in a session that did not write the change. A C may read B where a middle-tier change is reviewed by the person, or in the session, that wrote it. A person who asked an agent for a change did not write it. |
| D10, Level B, its test and the step to it | An A may read B where it was held there only because a person approves a class of releases in advance. |
| D10, the test for Level C and the step to it | A C may read B where a class approved in advance allows a release that cannot be undone and had not yet made one, or where only the version was counted and not the data. |
| D2, Level D and its test | A D may read C where agents read the personas only now and then. Under the scoring rules v1.8, a B may read C where it was held there only because the personas are refreshed on a schedule, often enough that questions find them current. |
| D1 and D3 | None of their own: their essays changed, and the reading notes, which the last row covers. Under the scoring rules v1.8, a B may read C where it was held there only because the record is worked on a schedule, often enough that questions find it current. |
| Any dimension | A level scored from its description alone, or from its test alone, may move where the other does not hold. A level lost only because the practice had gone past what the level describes, or had automated what it calls manual, may be regained. |

A score moves down only where a looser reading had held it up. The five levels, their names and the thirteen definitions stand, and so do 62 of the 65 level texts.

Changed:
- `ai_native_sdlc_maturity_model.md`: "How to read this model"; D8 at Level C, its test and its step from B to C; D10 at Level B, its test and its step from A to B; D10's step from B to C and that step's test; and the version lines.
- `shared_intelligence_layer.md` to STD-SHARED-INTELLIGENCE v1.5: its reading notes, and D2 at Level D with its test.
- `deep_dives/d1.md` and `deep_dives/d3.md`: they described a "standing feed", which the shared layer stopped asking for in v1.3, and D1's first step now names the one kept record. D1's closing note loses a sentence that was out of date.
- `deep_dives/d10.md`: its first step says that an approval may cover a class of releases in advance.
- `README.md`: the version, and the layer's.
- `short_form.yml`: the cells for D2 at D, D8 at C and D10 at B were read against their new definitions and still hold, so no cell is re-worded.

Work Item OKF-TOGAF#315.

## v1.6.0 — 2026-12-28

**The model asks for stated ideals, sources read, and waits counted.** Eleven of the thirteen dimensions change: D2, D3, D4 and D6 to D13. D1 and D5 stand, and so do the five levels and their names. Ratified by David Facer ("Approve the SDLC model's new words as CC's 1664 brief gives them, in the two files it names, whose changed words I have gone over on DT2's page, the essays and the no-guessing rule among them, with the shorter step from C to D in D10 and the no-guessing rule in my voice, so that the scoring rules come to me next on a line of their own, which serves my intent to maintain theory and evidence as parallel, coupled efforts -- David Facer 12/28/2026"), drafted by DTOG and traced by DT2. The scoring rules that match, `SPEC-D6-SCORE` v1.7 in the practice's own repository, were ratified before the release ("Ratify the SDLC scoring rules, version 1.7, as CC's 1666 brief gives them, in DT2's draft with the three choices it names, to take the place of version 1.6 when the model's new version is released and before any run, which serves my intent to maintain theory and evidence as parallel, coupled efforts -- David Facer 12/28/2026").

**D8 is rewritten. A D8 score against v1.5.0 or earlier is not comparable with one against v1.6.0, at any level.** In the other dimensions a score may move as follows:

| Dimension | A score taken against v1.5.0 may move |
|---|---|
| The two notes on people and agents | Either way, in any dimension that names a function. Up, where a test couldn't be applied to one person with several agents. Down, where a function's people have what the level asks and its agents don't. |
| D1 | None of its own. The reading note restates what the test for B already asks. |
| D2 | A D may read C where a requirement does not name the personas it serves, or an agent does not read them there. |
| D3 | A B may read C where the thesis was revised after it was first issued and before any launch. |
| D4 | A D may read C where specifications generate reliably and do not say what the builder may decide or what it does at a gap. |
| D5 | None of its own. |
| D6 | A D may read C where agents are given the rules and work from their memory of them, or where the standards aren't kept in one corpus that agents can traverse. |
| D7 | A B may read A where test-first is claimed with no failing record. A C may read B where generated tests have never been shown to fail, or where what a test covers is stated from its author's description and wasn't measured. |
| D8 | Rewritten. A score against v1.5.0 is not comparable at any level. |
| D9 | A B may read A where several agents share one copy, or where a change can't be traced to its agent and session. A C may read B where its environments are defined as code and its agents' workspaces are still made by hand. |
| D10 | A B may read A where the ask for an approval does not state what the release changes and what was verified, or the approver's words are not recorded. |
| D10 | A C may read B where changes release with no class approved in advance; where a class approved in advance holds a release that cannot be undone or one an obligation requires a person to approve; or where a change lands without checks that passed on the state an earlier one left. |
| D10 | A D may read C where approval is automated with no named giver or conditions, or a class's standing cannot be shown from its record. |
| D10 | A C held there only because it kept per-release approval for what cannot be undone may read D. |
| D11 | A C may read B where acts carry no reference to their work and intent, or where attribution or authority rests on the actor's own statement. A D may read C where authority is checked when work is planned and not when the act happens. |
| D12 | A B, C or D may read one lower where traces are mature and decisions and plans are not recorded, structured, or oriented from. |
| D13 | A C may read B where the cycle is tracked by stage and waiting is not separated. |

Where a level's rule builds on the level below it, a change at one level can move a score at any level above. A practice scored against this version reads each changed dimension from its lowest changed level up.

Changed in the matrix:
- **D4:** a specification says which decisions are the builder's, and what the builder does where it is silent.
- **D6:** the standards live in one corpus agents can traverse, and are read at their source and again after a loss of context.
- **D7:** a test is on record failing first; generated tests are shown able to fail; what a test covers is measured.
- **D8:** rewritten, from catching defects by inspection to stating what an acceptable change must show and removing the causes of what falls short. Its step from C to D is named lumpy (README, Open items).
- **D9:** agents' workspaces are covered: no collisions, no waiting for a place to work, and each change traceable to its agent and session. From C up an environment includes them.
- **D10:** an approval is asked for in a stated form and recorded in the approver's words; at C a class of release is approved in advance; at D its standing is earned from the record; and a change is validated against the state it lands on.
- **D11:** the floor adds the work and the intent an act serves, established by the admitting system and not by the actor; at D authority is checked when the act happens. The five conditions are cited from the Strata page.
- **D12:** decisions and plans are recorded, then linked, and then what an agent orients from, with a test that it can.
- **D13:** at C, waiting is separated from working and counted by kind.
- **How to read this model:** two sentences, on the no-guessing rule and on people and agents. **Cross-dimension boundaries:** four new notes, D6 / D12, D7 / D8, D8 / D12 and D9 / D11.

Changed beside it:
- `shared_intelligence_layer.md` to STD-SHARED-INTELLIGENCE v1.4: D2 at D, one test in D3, and two reading sentences.
- `no_guessing_rule.md` added: a second rule for the family, in David Facer's words.
- `deep_dives/`: D8 rewritten; D2, D4, D6, D7 and D9 to D13 revised.
- `short_form.yml`: 18 of the 65 cells re-worded. Three more had definitions that changed; they were read again and still hold. The other 44 definitions are unchanged.
- `README.md`: the definitions of D8, D9 and D11 follow the matrix.

Work Item OKF-TOGAF#304.

## v1.5.0 — 2026-10-18

**D1–D3 measure how current the intelligence is when a question arrives, not how often it is updated.** `shared_intelligence_layer.md` moves to STD-SHARED-INTELLIGENCE v1.3, ratified by David Facer ("I ratify STD-SHARED-INTELLIGENCE v1.3 and SPEC-D6-SCORE v1.6 as 480-CC prepares them, with 235-DT2's fix and answers and 236-DT2's list removals, as 483-CC applies them -- David Facer 10/18/2026"), drafted by DTOG and traced by DT2.

**Three kinds of D1–D3 score against v1.4.x are not comparable with scores against v1.5.0.** An A for want of a cadence may read B, where one written method and one kept body of intelligence exist and the later work revises the earlier. A C that rested on a feed, with no evidence that questions are answered from it as it stood, may read B. A B whose cycles each start afresh, with nothing kept for the next to build on, may read A; a B where each edition carries the last forward and states what changed reads B.

Changed, in `shared_intelligence_layer.md`:
- B in each dimension: one method and one kept corpus, record or set, current as of the last time it was worked, whether a schedule or a question occasioned the work.
- C in D1 and D3: the answer already there when the question arrives, the answering entries dated before it, and any question that had to wait recorded as a gap. D2's C is unchanged.
- D3 at D: "the competitive record, kept current" and "a record of their own", where it said "feed".
- A reading sentence under "How to read this layer", and the lists of the models that inherit the layer removed (STD-MODEL-PARTS v1.1 §3.7).

In the matrix: the basis line, the D1–D3 section and the closing status line cite the layer at v1.3. No D4–D13 text changed. The short form's D3 B and C cells are re-compressed for the new definitions. Work Item OKF-TOGAF#213.

## v1.4.3 — 2026-10-17

**Layout only: text-neutral under STD-MODEL-PARTS v1.1.** The matrix and the shared layer move into the family's common form (§5.2): levels as `### A — Nascent` headings, transitions as `**Transition from A to B** — <title>` with every title kept, each sustainment as one `**Sustainment:**` paragraph, the layer's three vantage paragraphs marked `**Vantage:**`, and every paragraph one line. The reading rules take the common title, "How to read this model", and the boundaries "Cross-dimension boundaries". A basis line under `## D1–D3.` names the layer's home. `sdlc_transition_states_d4_d13.md` is retired: the matrix is the one home of D4–D13's transitions and verification lines (§3.2), as David Facer named it in ratifying STD-MODEL-PARTS; the file can still be read at v1.4.2. It had drifted from the matrix in seven passages since the notes were folded into the matrix on 2026-07-27: six by punctuation, and D12's sustainment by words, where the file kept "sanction/runtime" and the matrix reads "delivery-runtime". The matrix's text is the model's and stands; the file's goes with it. The README states the version rule of §4C. No word of any level, transition, verification, sustainment, definition, reading rule, threshold state or boundary changed, as the release check's text-neutral test shows against v1.4.2; scores against v1.4.2 are unaffected. STD-SHARED-INTELLIGENCE v1.2, unchanged. `tools/release-check.js` and `tools/model-parser.js` are the practice's template's current copies. Work Item OKF-TOGAF#205.

## v1.4.2 — 2026-10-17

**The level names move to their one home.** `family_maturity_levels.md` lands beside the shared layer as STD-FAMILY-LEVELS v1.0 (STD-MODEL-PARTS v1.1 §3.6), its text approved by David Facer ("Approve the family file's text as DTOG-family-levels-text gives it; CC lands it in SDLC's #204 release -- David Facer 10/17/2026"). The matrix's names section becomes the five names and a pointer to that file at this tag (STD-MODEL-PARTS M3): its table, its list of models, its lock date and its pointer into the practice's private corpus go, and the one-line descriptions now read with the long dash. The D1–D3 section no longer names the models the layer is shared with (§3.7); the README links the family's page instead. No level, transition or verification changed; scores against v1.4.1 are unaffected. STD-SHARED-INTELLIGENCE v1.2, unchanged. `tools/release-check.js` and `tools/model-parser.js` are the practice's template's current copies. Work Item OKF-TOGAF#204.

## v1.4.1 — 2026-10-16

**One citation, and nothing else.** The matrix's closing status line named `shared_intelligence_layer.md` as STD-SHARED-INTELLIGENCE "v1.1 as of 2026-10-06"; v1.4.0 moved the layer to v1.2 and its other citation with it, and missed this one. It now reads v1.2. No level, transition or verification clause changed; scores against v1.4.0 are unaffected. On the owner's line "Release SDLC v1.4.1 for the status line's v1.1 citation as 361-CC describes, and push it with the site's pin -- David Facer 10/15/2026". Work Item OKF-TOGAF#200.

## v1.4.0 — 2026-10-16

**D1–D3 read the same from every function's chair, and D is stricter for two of them.** `shared_intelligence_layer.md` moves to STD-SHARED-INTELLIGENCE v1.2, ratified by David Facer ("I ratify STD-SHARED-INTELLIGENCE v1.2 as DTOG-200-fixes settles it, with Fix 1's last clause as 196-DT2 replaces it ... -- David Facer 10/15/2026"), drafted by DTOG and tested by DT2 against the reconciliation record's five axes, passage by passage.

**D1 and D3 scores at D against v1.3.x are not comparable with scores against v1.4.0.** At D, market discovery (D1) and positioning and competitive intelligence (D3) now also require that no function keeps its own version, as buyer and user personas (D2) already did. An organization at D on D1 or D3 whose functions keep separate versions reads C under v1.4.0. Below D no maturity state moves.

Changed, in `shared_intelligence_layer.md`:
- Where D1–D3 named Product as the owner below D, they name one function, typically Product; at the step to D and at D they name Product among the consumers.
- A reading-from-a-chair paragraph under "How to read this layer": each model scores from its own function's chair; where its function keeps none, the asset the organisation keeps; where more than one function keeps one, the highest level that holds with evidence, as the scoring instrument's select rule reads it. Where functions keep separate versions, each model scores its own and the distance between the scores is the finding.
- D2 at D: each buyer and user persona is kept once, in the shared set.

In the matrix: the citation of the layer reads v1.2. No D4–D13 text changed. The short form's D1–D3 cells were re-verified against the new definitions and stand unchanged. Work Item OKF-TOGAF#200.

## v1.3.1 — 2026-10-08

**One citation, and nothing else.** The matrix cited `shared_intelligence_layer.md` as `STD-SHARED-INTELLIGENCE` v1.0.0 where it hands D1–D3 to it; the layer has been v1.1 since 2026-10-06 (v1.3.0, below). The citation now reads v1.1. No level, transition or verification clause changed; scores against v1.3.0 are unaffected. Found by an outside reading of aimaturitymodels.com's full digest (OKF-TOGAF#169).

## v1.3.0 — 2026-10-06

D11 (Security & compliance) rewritten, and D1–D3 gain verification
statements: one release for both. Ratified by David Facer ("D11 adopted
as revised 10-05, with 94-DT2's advice ... -- David Facer 10/5/2026";
"I ratify #143's twelve clauses. Ship D11. David Facer 10/6/2026").

**D11 scores against v1.2.0 are not comparable with scores against
v1.3.0.** Agent identity moved from C to B, and the walls moved from B
to C and D, so an organization's D11 score on the old ladder cannot be
read across to the new one.

Changed:
- D11 rewritten around three properties: every agent action
  attributable; bounded to its authorized extent and least-privileged
  against a declared minimum each role documents; and observed, so that
  departures from the minimum are read as telemetry. Refusal is reserved
  for the floor every act must carry (a named actor and an authority
  path), the irreversible, and what an obligation names. Further
  refusals are earned from the departure log at C→D and mediated at the
  point of action at D; E is the loop over the controls that were hit
  and the ones that never fired. The "[Deferred -- needs further
  research/context]" marker and the draft caution are removed: the
  research they asked for is the practice's own record.
- D11's B→C is named a lumpy transition (README, Open items); the
  earlier candidate, D11's C→D in v1.2.0, no longer exists in that form.
- Cross-dimension boundary checks: D8/D11 reworded; D6/D11 and D11/D12
  added.
- `shared_intelligence_layer.md` to STD-SHARED-INTELLIGENCE v1.1: twelve
  verification statements, one after each D1–D3 transition. No level,
  transition or sustainment text changed.
- `guardrail_rule.md` added: the family's guardrail rule, in David
  Facer's words, cited from *How to read this matrix*.
- The maturity-level-name table names the Enterprise Architecture model,
  which uses the same five names.
- Derived files follow: `sdlc_transition_states_d4_d13.md` v0.3,
  `short_form.yml` v1.2.0 (D11 re-compressed, its flag removed),
  `deep_dives/d11.md` rewritten.

Not changed: every other dimension's levels, transitions and
verification statements. `ai_native_sdlc_maturity_model.xlsx` is not
regenerated: its D1–D3 were already pending, and D11 now is too.

Drafting: the D11 text is DTOG's, revised with DT2's advice and adopted
by the owner; the D1–D3 statements are DTOG's, ratified by the owner;
landed by CC (OKF TOGAF, briefs/2026-10-01-svm-tranche-3/).

## Earlier unversioned changes — 2026-07-27/28

Two wording fixes (2026-07-28), caught in a cold AI-read of the family's
new digest (aimaturitymodels.com's `/ai`, `/llms.txt`) -- David's own
review, not this repo's own testing:
- `shared_intelligence_layer.md`'s "Canonical-source rule" still read
  future-tense ("Upon owner ratification and issuance..."), even though
  this same document's own Changelog records ratification as already
  complete (2026-07-23). A cold reader with no other context could
  reasonably wonder whether the rule was active or only proposed.
  Retitled "Canonical-source rule — in force" and reworded to present
  tense. No change to what the rule actually says.
- `ai_native_sdlc_maturity_model.md`'s closing Status line called D4-D13
  a "locked baseline" without stating that D11 sits inside that baseline
  in an explicitly provisional state (marked deferred at its own
  definition). The two facts don't conflict, but leaving the reader to
  reconcile them invites exactly the wrong read -- either treating D11
  as fully settled or silently excluding it. Now states directly that
  "locked baseline" describes the issued matrix as a whole, not a claim
  every dimension is equally settled.

`deep_dives/` updated for consistency with the matrix consolidation above
(2026-07-27). No version bump -- same derived-content treatment as
always. Two changes:
- Maturity-level names (Nascent / Modeled → Integral / Telemetric)
  added to each dimension's section headers, matching the vocabulary
  now used throughout `ai_native_sdlc_maturity_model.md` and
  aimaturitymodels.com.
- A real drift bug caught and fixed: `d6.md` and `d9.md` still
  presented their C→D "lumpy transition" and Level E ceiling questions
  as open, unresolved flags -- but `README.md`'s own Open Items section
  already recorded both as **resolved 2026-07-24**, with David's direct
  quotes. Both files' inline cautions and footers rewritten to reflect
  the resolution rather than the stale open-flag framing. `d11.md`'s
  flag is unchanged -- it's genuinely still open. Footer wording across
  the other D4-D13 files ("locked and draft content") updated too, since
  the transition/verification content is canonical now, not draft.

D4–D13 transition/verification notes and maturity-level names folded into
`ai_native_sdlc_maturity_model.md` (2026-07-27). Two gaps, both requested
directly: the public canonical matrix on GitHub still read as bare A–E
level definitions with no transition guidance visible in the document
itself (the transition/verification content existed only in the separate
`sdlc_transition_states_d4_d13.md` companion, landed 2026-07-26), and it
never carried the family-wide maturity-level names (Nascent / Modeled /
Continuous / Integral / Telemetric) already locked and live on
aimaturitymodels.com. No version bump -- same category as the D2 header
rename above: consolidation and presentation only, not a change to any
dimension's maturity content. Specifically:
- Each of D4–D13's five levels now shows its own inline transition to
  the next level (A→B, B→C, C→D, D→E) with a verification clause, and
  Level E shows a sustainment note instead of a further transition --
  verbatim from `sdlc_transition_states_d4_d13.md` v0.2, restructured
  to interleave with the level text rather than living in a separate
  file (the same interleaved shape `shared_intelligence_layer.md`
  already uses for D1–D3). The Cross-dimension boundary checks section
  from that same file is folded in too, as its own section near the end.
- A legend maps A–E to their family-wide names near the top of the
  document, and each `**Level X**` heading throughout D4–D13 now reads
  `**Level X — Name**` (e.g. "Level A — Nascent"), matching the column
  headers already used on aimaturitymodels.com's Whole-Model View.
- `sdlc_transition_states_d4_d13.md` is unchanged and remains the
  machine-readable file aimaturitymodels.com's build pipeline actually
  parses -- the two are meant to stay identical in substance going
  forward, not independently edited; see that file's own README entry.

D2's name corrected (2026-07-27), `shared_intelligence_layer.md`:
"Buyer/user persona development" → "Buyer & user persona development"
-- wording only, no change to the dimension's actual scope or maturity
content. David's own rename, requested at aimaturitymodels.com's
Whole-Model View column-width fine-tune (short_form.yml's digest title
already carried this wording -- this brings the canonical header back
in sync with it, rather than leaving the two disagree). Since D1-D3
are shared with the AI-Native PDLC Maturity Model, this rename applies
there too the next time PDLC's own content is built from this file.

Added `sdlc_transition_states_d4_d13.md` (2026-07-26), the canonical
A→B/B→C/C→D/D→E transition notes and Level E sustainment notes for
D4–D13, each transition carrying a testable verification clause
(D1–D3's equivalent content lives in `shared_intelligence_layer.md`).
No version bump — same category as `short_form.yml` and `deep_dives/`:
derived content reviewed against this matrix at `v1.2.0`, not a change
to any dimension's maturity content. v0.1 was reviewed by Deputy
TOGAF against the locked matrix dimension-by-dimension; four sections
were revised into v0.2 (D4 C→D, D5 A→B, D5 C→D, D6 C→D) before
landing — see the file's own PROVENANCE note and
`briefs/2026-07-26-transition-states-canonize/` in the governance
corpus for the full review. D11 carries a draft-caution note inheriting
this dimension's provisional research status.

## Unreleased — 2026-07-23/24

Added `short_form.yml`, a one-sentence-per-cell compression of all 13
dimensions derived from this matrix and `shared_intelligence_layer.md`,
for consumption by external sites (aimaturitymodels.com's Whole-Model
View). No version bump — this is a derived rendering, not a change to
any dimension's maturity content, same category as
`ai_native_sdlc_maturity_model.xlsx`. Carries visible flags for the
three dimensions with open review items (D6, D9-E, D11) rather than
presenting them as settled.

Added `deep_dives/` (2026-07-24), narrative Per-Dimension Deep-Dive
content for aimaturitymodels.com, one file per dimension. Same
no-version-bump reasoning — derived content, not new maturity data.
Same three dimensions (D6, D9, D11) carry a visible under-review note.

`short_form.yml` finalized (2026-07-24, later same day) — all 65
cells rewritten to a uniform 7-9 words each (verified
programmatically), AI/agent role stated in every cell. `version`
bumped 1.0.0 → 1.1.0 (wording refinement of the compression itself,
not a change to `source_matrix_version`, which stays 1.2.0 — this
file's own content, not the underlying matrix). D6 and D9-E's open
review items **resolved** by David directly the same day — see this
file's own entries above and the README's Open Items section for the
quotes. D6's and D9's flags removed from `short_form.yml`
accordingly; D11's flag remains, unresolved. Family-wide A-E axis
vocabulary locked as a separate, related decision (Nascent / Modeled
/ Continuous / Integral / Telemetric) — applied on aimaturitymodels.com
as column headers, not part of this file's own content.

## v1.2.0 — 2026-07-23

D1–D3 reconciled and extracted to a new canonical source shared with
the AI-Native PDLC Maturity Model. Ratified by David Facer ("I ratify
the D1–D3 reconciliation — David, 7/23/26").

Changed:
- D1 (Market discovery & definition), D2 (Buyer/user persona
  development), and D3 (Positioning & competitive intelligence) are
  removed from this file's own text and inherited by reference from
  the new `shared_intelligence_layer.md` (`STD-SHARED-INTELLIGENCE`
  v1.0.0). This matrix no longer maintains its own copy of D1–D3.
- One real maturity-state revision, confirmed by a fifteen-cell,
  five-axis reconciliation against the predecessor text: D2-B moves
  from "AI assistance is ad hoc" to "a consistent AI-assisted
  research and synthesis method," for coherence with D1-B and D3-B,
  which already used identical cadence/method language at that
  letter. The other fourteen cells carried forward unchanged or with
  wording clarification only — no other maturity-state shift.

Added:
- `shared_intelligence_layer.md` — the new canonical D1–D3 source,
  full reconciliation record, and the canonical-source rule governing
  it (sole source of truth; SDLC and PDLC inherit by reference;
  derived distributions may embed rendered copies but are not
  independently editable; changes propagate atomically).
- `d1-d3-superseded-v1.1.0.md` — the predecessor D1–D3 text, preserved
  verbatim as it read through the locked `v1.1.0` release, kept as
  regression control and historical evidence, not current authority.

Unchanged: D4–D13 and all A–E level definitions for those dimensions;
the Pre-AI/Exempt mechanics; all prior assessments against D4–D13
remain valid. Assessments scored against the old D1–D3 text should be
read through this changelog, the same way v1↔v2 stratum letter
changes are read through their own translation table elsewhere in this
practice's governance.

Provenance, stated precisely: the reconciliation methodology and
framing came from a conversation between David Facer and Craig (an
ontologist). The fifteen-cell analysis and disposition record is
David Facer's own direct work, not delegated. Full record:
`shared_intelligence_layer.md`'s own Reconciliation Record section,
and the governing corpus at
`briefs/2026-07-23-d1-d3-reconciliation/` (`OKF TOGAF` repo).

## v1.1.0 — 2026-07-21

Added:
- Pre-AI threshold state (outside the A–E scale): honest on-ramp
  position for organizations beginning AI adoption; transition
  velocity note distinguishing existing discipline (predicts speed)
  from starting level.
- Exempt designation (governed stance, per dimension): deliberate,
  constraint-cited exclusion of a dimension from AI adoption.
  Requires citable regulatory, contractual, or corporate-policy
  constraint; excluded from aggregates; always rendered; reviewable.
- Assessment schema: Pre-AI and Exempt(constraint-ref) as legal
  values; readiness_note and review_trigger fields.

Unchanged: all thirteen dimensions; all A–E level definitions;
all prior assessments remain valid.

Acknowledgments: the Exempt mechanism was driven by practitioner
feedback from a regulated contact-center context — the observation
that some dimensions can be necessarily AI-free by regulatory or
corporate requirement, and that a credible model must govern that
case rather than penalize it.

## v1.0.0 — 2026-07-15

First locked baseline. The 13 capability dimensions and their A–E maturity ladders are locked as drafted — content unchanged from the reviewed strawman. Changes in this release are currency and packaging, not model content:

- Strawman framing retired (draft banner, "Straw-man complete" status lines).
- Filenames normalized: `ai_native_sdlc_maturity_model_STRAWMAN.xlsx` → `ai_native_sdlc_maturity_model.xlsx`, `ai_native_sdlc_maturity_model_MATRIX.md` → `ai_native_sdlc_maturity_model.md`; internal references fixed.
- Source-of-truth declaration inverted: the markdown matrix governs; the spreadsheet is a derived rendering.
- D12 definition synced: a scoping sentence (build-time vs. runtime-decision-path observability) that existed only in the spreadsheet now appears in the markdown matrix and README.
- D13 (feedback loop velocity) established as the model's executive anchor in the README, per reviewer feedback (`feedback_log.md`, F-004).
- License replaced with the canonical CC BY 4.0 legal code (machine-detectable).
- Link added to the live self-assessment tool.
- Stale Word-export `index.htm` removed.

Known open items (D9 top-of-ladder, lumpy-transition candidates, and others) are documented in the README's *Open items* section and carried forward deliberately.

## Pre-1.0

Strawman drafted June 2026; shared with select practitioners for review via LinkedIn 2026-06-16. Reviewer feedback tracked in `feedback_log.md` from that date.
