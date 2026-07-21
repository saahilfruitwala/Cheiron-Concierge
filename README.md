[README.md](https://github.com/user-attachments/files/30244966/README.md)
# Cheiron Concierge

Cheiron Concierge turns a company name into an evidence-backed, human-approved
profile of that company and its drug assets.

It is one system with two jobs:

1. **Internal research tooling (R&D and BD).** Point it at any company and get
   a defensible map of who they are and what they have: corporate family,
   pipeline assets, development stages, regulatory status, and the exclusions
   (what looked like theirs but is not) -- every claim traceable to a public
   source. Use it for competitive intelligence, pipeline landscaping, and
   due diligence on BD opportunities.
2. **Client onboarding.** When a client signs on, the same machinery compiles
   their **profile** -- the `onboarding_projection` -- which downstream Cheiron
   systems consume. Because the profile is built from attributed evidence and
   every accepted fact passed human review, it is safe to build regulated
   work on top of it.

The same pipeline serves both jobs; the difference is only who reads the
output and what they do with it.

## Why it exists

Scraping and LLM extraction can produce a company profile in minutes -- and
none of it can be trusted for regulated work. Facts arrive without
attribution, marketed comparators masquerade as pipeline assets, and nothing
distinguishes "the model said so" from "the FDA says so."

Concierge fixes this structurally, not by policy:

- **Every claim carries provenance.** Six axes on every assertion: who said
  it, on what authority, in which domain, over what time span, from which
  evidence artifact, valid as of when.
- **The agent can only propose.** The runtime emits candidate assertions and
  proposals; a human reviewer promotes them, under a per-tenant `control_mode`
  policy that sets how many: `single` (one reviewer -- the default, for internal
  research) or `dual` (two distinct reviewers -- for a regulated client
  onboarding). A tenant may also opt into `autonomous`, where the DETERMINISTIC
  engine (never the model) accepts fully-gate-cleared facts with no human. Even
  then the agent/model only proposes, and the contracts forbid a machine from
  faking a human sign-off. (See "Reviewer tiers + the autonomous wall-removal".)
- **Promotion fails closed.** Thirteen semantic gates check authority,
  entitlement, jurisdiction, freshness, and consistency. A gate that has not
  explicitly passed blocks promotion; "pending" is never "go".

## Inputs and outputs

**In:** a seed -- a company name, ticker, or website. Optionally a scope
(`scope_frame`) narrowing the engagement: a sponsor asset program, a CRO
study, a CDMO project, a BD opportunity, a CMC dossier, or a change-impact
assessment.

**Consulted sources (public, licensing-tiered):** ClinicalTrials.gov, EU
Clinical Trials Information System (CTIS / euclinicaltrials.eu), OpenFDA
(Drugs@FDA + Purple Book, plus FAERS adverse-event disproportionality and
product labeling), EMA centrally-authorised medicines (EU) and Health Canada
Drug Product Database (CA) -- non-US regulatory approvals whose citations can
corroborate a US FDA fact across a distinct authority class -- plus UK Companies
House and JP EDINET (keyed corporate identity/family), SEC EDGAR, GLEIF LEI,
ChEMBL / GSRS / RxNav (molecule identity + mechanism/target), scholarly
literature (PubMed / Crossref / OpenAlex) and open-access status (Unpaywall /
Europe PMC), USPTO PatentsView (IP
landscaping), Tavily/Exa web search (press, IR, pipeline pages; never stored as
raw copyrighted text), and domain-targeted registry queries for
legacy EUCTR, ANZCTR, and ISRCTN (transient tier).

**Out, in order of refinement:**

| Artifact | What it is | Who consumes it |
| --- | --- | --- |
| `DiscoveryDraft2` | The reviewable draft profile: asset candidates, the company's own marketed products, an exclusion ledger (every dropped comparator with its reason and holder), evidence links, and honest gaps. Nothing minted. | A human reviewer (Airlock station) |
| Candidate assertions + proposals | The draft lowered into ledger form: every property is a `source_assertion` with six-axis provenance, queued for review. | The Decision Desk |
| Accepted assertion ledger | Claims that passed the gates and human review (`control_mode` = one reviewer by default, or two for regulated onboarding; or the deterministic engine under `autonomous`). The source of truth. | Everything downstream |
| `onboarding_projection` | The client profile: the accepted partition projected into one reviewable, hash-pinned document. | Downstream Cheiron systems, the client |
| Audit trail | Every decision, its `^user:` attribution, and a replayable journey (`run_id` + `seq` addresses any moment). | Compliance, QA, the Memory station |

The draft handback and the downstream dossier/profile can be used three ways in
the app: as a formatted print/PDF handoff, as a dynamic on-screen explorer over
the same fields, and as an exact JSON export of the already-loaded payload.

Alongside those, a compiled profile emits two DERIVED reading aids -- advisory,
never accepted:

- a **narrative summary** -- a short verbal restatement of the just-compiled
  profile, produced by the "writing" model lane. It is a reading aid a reviewer
  skims first: it restates ONLY grounded facts and honest gaps, never asserts a
  fact of its own, and carries a standing caveat that it is not an accepted,
  verified, or reviewer-approved record. It is a first-class output beside the
  `onboarding_projection` and its evidence, always labeled advisory (never a
  green / accepted record).
- a **CMC candidate-workflow surface** -- a compact, per-asset reading of which
  manufacturing/control (CMC) workflows an asset's facts put in scope, organized
  by CMC lifecycle **pole** (post-approval lifecycle management vs NDA/BLA filing
  readiness) so it reads as a use case, not a bare id list. It leads with a
  derived **CMC relevance narrative** -- prose tying each asset's modality/phase
  state to the poles and their assurances -- and a one-line **CMC positioning**
  summary is surfaced on the dossier Overview (and in the export document of
  record). It is structural and honestly labeled `authoritative: false`; the
  narrative is advisory and minted from nothing. See
  [CMC use-case alignment](#cmc-use-case-alignment-the-b1-b4-bundle-poles).

## How it works

```
seed --> DISCOVER --> DRAFT --> lower (no mint) --> RECONCILE --> human REVIEW --> ACCEPTED --> PROJECT
         public       human                         candidates    dual-control     ledger       client
         sources      confirms                      + proposals   key-turn                      profile
```

- **Discover** (`tools/discovery/`): resolve ONE legal entity and its
  corporate family, harvest trials and regulatory records, classify each
  intervention's ownership against local FDA/Purple Book indexes, merge
  cross-name variants of the same molecule (optional, drug-identity-backed),
  and stage each asset. Two modes, both launchable from
  the app: **Mode 1**, a deterministic sweep; **Mode 2**, an LLM-agent
  investigation for the hard 20%. The agent works at a chosen latitude
  (guided / assisted / autonomous), every step lands in an audit trace, and
  it can only propose. Both modes emit the same draft shape; neither can
  mint anything. Runtime model settings do not affect Mode 1 or the non-SDK
  heuristic runner; only model-backed lanes read them.
- **Reconcile** (`tools/reconcile/`): extract claims from evidence, resolve
  entities, group contentions, tier confidence, run hypothesis tests under
  budget, and recommend -- deterministically. The LLM only extracts; it never
  decides a tier or a recommendation. Extraction can run with one configured
  model or a multi-model swarm; advisory QA/QC can run in Concierge, single,
  or swarm mode.
- **Review** (the Experience app, `web/` + `tools/server/`): the shipped surface
  is the `/x` "Continuous Instrument" -- ONE morphing stage
  (compose -> running -> resolution -> dossier) whose running rail is driven by
  REAL profiler phase events over SSE (`useProfilerStream`), never a timer, so a
  mid-run refresh replays losslessly; a live run is cancellable and streams
  bounded, no-mint mid-run interim candidate facts as they lower. It renders the
  same chain of custody the backend enforces -- the seven-station journey
  (Assembly, Airlock, Run view, Decision Desk, Daylight, Dispatch, Memory) is the
  conceptual custody model -- plus the deep tabbed Dossier, The Line, and
  Settings. Every surface runs against the real API by the returned `run_id`,
  sits behind authentication, and shows any autonomous engine-accepted facts as a
  DISTINCT, non-authoritative machine partition -- never merged into the
  human-accepted set. The server stamps the reviewer identity; the client holds
  no authority. (The earlier seven-route station app is retired in favor of the
  `/x` stage.)
- **Project**: the accepted partition becomes the `onboarding_projection`,
  attested over its exact hash, with an append-only activation receipt.

Runtime model choices are non-secret provider/model references. An operator
configures them in the app's Settings page, which stores any of NINE provider
API keys -- the model providers (OpenAI, OpenRouter) plus the source/retrieval
providers (Tavily, Exa, OpenFDA, NCBI, PatentsView, Companies House, EDINET) --
held server-side, masked-only, never echoed back to the browser, and picks the
models for four roles -- the agent, extraction, QA (quality control), and the
writing / narrative lane -- from presets. A UI-set key takes PRECEDENCE over an
env credential and is actually read by the matching adapter (store-first
resolution), so a UI key alone can activate an otherwise-inert keyed source. See
`docs/runtime-model-settings.md` for the mode matrix, key paths, Settings page
behavior, extraction swarm settings, and QA/QC settings.

## How it works, in detail

Everything below is the same pipeline, drawn out. (ASCII only, like the rest of
the repo.)

### 1. The macro pipeline (name in, verified profile out)

```text
   a company name / ticker / website
              |
              v
   +---------------------+   PUBLIC SOURCES (licensing-tiered)
   |      DISCOVER        |<-- ClinicalTrials.gov + CTIS, OpenFDA (Drugs@FDA +
   |  tools/discovery/    |    Purple Book + FAERS + labeling), EMA + Health
   |                      |    Canada, UK Companies House + JP EDINET, SEC EDGAR,
   |                      |    GLEIF, ChEMBL/GSRS/RxNav, PubMed/Crossref/OpenAlex
   |                      |    + Unpaywall/Europe PMC, USPTO PatentsView,
   |                      |    Tavily/Exa web search
   |  resolve ONE legal   |
   |  entity + family,    |--> every fetch = a WORM evidence_artifact
   |  harvest trials/regs |    captured at the post-redirect final_url
   |  classify ownership, |    (snippets are non-citable; raw copyrighted
   |  merge molecule vars,|     text never stored)
   |  stage each asset    |
   +----------+----------+
              v
   +---------------------+   The reviewable draft profile. NOTHING minted.
   |   DiscoveryDraft2    |   asset candidates + the company's own marketed
   |  (inert, no-mint)    |   products + an EXCLUSION ledger (every dropped
   +----------+----------+   comparator, with reason + holder) + honest gaps
              |
              |  human confirms at the Airlock station
              v
   +---------------------+   The draft LOWERED into ledger form. Each property
   |   LOWER (no mint)    |   becomes a candidate source_assertion carrying
   |  tools/server/       |   six-axis provenance, stamped inferred /
   |  lowering.py         |   analytical / candidate. Trusted code computes ALL
   +----------+----------+   provenance; the model authored none of it.
              v
   +---------------------+   extract -> resolve entities -> group contentions
   |     RECONCILE        |   -> tier confidence (T1/T2/T3) -> test under budget
   |  tools/reconcile/    |   -> recommend. DETERMINISTIC. The LLM only
   |                      |   EXTRACTS candidate claims; it never decides a tier
   |  candidate           |   or a recommendation.
   |  assertions +        |
   |  proposed_resolution |--> proposing_principal = ^system:  (NO reviewer)
   +----------+----------+
              v
   +---------------------+   The seven-station chain-of-custody journey:
   |   HUMAN REVIEW       |   Assembly -> Airlock -> Run -> Decision Desk ->
   |  web/ + tools/server |   Daylight -> Dispatch -> Memory. The SERVER stamps
   |                      |   the reviewer identity; the client holds no
   |  dual-control        |   authority and cannot mint.
   |  key-turn            |
   +----------+----------+
              v
   +---------------------+   Claims that passed the gates AND human review
   |  ACCEPTED LEDGER     |   (control_mode: 1 or 2 reviewers, or the
   +----------+----------+   autonomous engine). THE source of truth.
              v
   +---------------------+   onboarding_projection: the accepted partition
   |      PROJECT         |   projected into one reviewable, hash-pinned
   |  the client profile  |   document. + an audit trail (run_id+seq addresses
   +---------------------+   any moment) + an append-only activation receipt.
```

### 2. The two discovery modes (and where the machine may act)

```text
   MODE 1 (deterministic): a fixed owned-set sweep. Pure code. Same adapters,
                           same stages, no LLM orchestration.

   MODE 2 (agentic): an LLM agent orchestrates the SAME adapters + stages as
                     tools, at a chosen latitude. It can ONLY propose.

        GUIDED -----> pauses often for human approval of sensitive tool calls
        ASSISTED ---> pauses on some
        AUTONOMOUS -> never pauses (its spend ceilings still bound it)

   +---------------------------------------------------------------+
   | Four PURE structural guardrails halt fail-closed:             |
   |   check_no_minting . check_evidence_tool_produced .           |
   |   check_no_investigator_pii . check_input_no_secrets          |
   | The draft is assembled from a trusted ToolLedger, never       |
   | model-authored. Every step lands in a WORM audit trace.       |
   +---------------------------------------------------------------+
```

### 3. What a fact actually is -- the assertion ledger

The ledger is the source of truth. An entity is an immutable minted URN. Every
property/edge is one `source_assertion` row carrying six-axis provenance:

```text
   source_assertion
   +---------------------------------------------------------------+
   | subject_ref   urn:cheiron:asset:...                           |
   | predicate     asset:has_approval_pathway                      |
   | typed_value   "Accelerated Approval"                          |
   | evidence_refs [artifact_id, ...]  -> WORM at post-redirect URL |
   |                                                               |
   | SIX PROVENANCE AXES (who/what/when -- trusted code stamps all):|
   |   source_origin      regulator | journal | third_party | ...  |
   |   authority_basis    external | tenant | delegated |          |
   |                      inferred_or_analytical                   |
   |   claim_domain       public | tenant_private | analytical |   |
   |                      forecast                                 |
   |   temporal_scope     current_as_of | historical | projected   |
   |   derivation_method  deterministic_extract | llm_reconciled|..|
   |   review_status      candidate | verified                     |
   +---------------------------------------------------------------+

   ANTI-LAUNDERING (structural, not policy):
     external / inferred origin  --X-->  a current tenant_private claim
     (a model or a web source can never assert authoritative current tenant
      state; enforced by the contract shape AND gate SG-1)
```

### 4. The promotion decision -- who is allowed to mint

```text
   a candidate assertion + its gate context
                 |
                 v
   +----------------------------------------------------------+
   | 13 SEMANTIC GATES (+ a section gate)                     |
   | authority . entitlement . data-use . security-label .   |
   | jurisdiction . manifest-path . semantic-compat .        |
   | dimension-migration . live-evidence . answered-blocker. |
   | slug-path . completeness . model-authored-field         |
   |                                                          |
   | each gate -> PASS | FAIL | NOT_APPLICABLE |             |
   |              PENDING_VALIDATOR                           |
   |                                                          |
   | UNKNOWN / missing / thrown / unset  ->  PENDING          |
   | (a PASS must be EXPLICITLY earned; PENDING is never go)  |
   +---------------------------+------------------------------+
                               v
              promotion_admissible(context)
              admits IFF every applicable gate is PASS or NOT_APPLICABLE
              any FAIL or PENDING (incl. an unconfigured policy) -> BLOCK
                               v
              admissible == True  (necessary, NOT sufficient to mint --
                                   a MINTER must still act)
                               |
            +------------------+-------------------+
            v                                      v
       HUMAN LANE                            MACHINE LANE (opt-in)
    control_mode single (1 reviewer,      control_mode autonomous: the engine
    the DEFAULT) or dual (2)              mints (into the accepted projection)
```

### 5. The three fates of a fact -- and the partition wall

There are exactly three outcomes, and the two "accepted" outcomes live in
physically separate partitions so no reader can confuse them.

```text
   +-------------------------------------------------------------------+
   | A. HUMAN-VERIFIED ACCEPTED  (the default, the source of truth)     |
   |                                                                   |
   |   admissible=True  ->  a ^user: reviewer turns the key            |
   |   control_mode single (DEFAULT): that ONE key mints. control_mode |
   |   dual: a DISTINCT reviewer #2 also turns it (regulated onboard)  |
   |   cumulative check re-runs on EVERY vote; the server stamps       |
   |   reviewer_principal (the client never can)                       |
   |       v                                                            |
   |   resolution { outcome: verified_candidate,                        |
   |                reviewer_principal: ^user:... }  -- mints -->        |
   |   accepted_assertion  ->  project_accepted                         |
   |                       ->  accepted_projection_hash                 |
   +-------------------------------------------------------------------+
              ^                                     ^
   ============ THE PARTITION WALL (physical, not a filter) ===========
              |  accepted_projection_hash is BYTE-IDENTICAL whether or
              |  not machine rows exist. A default read, or any
              |  "accepted"-matching read, returns EXACTLY the human set.
              v
   +-------------------------------------------------------------------+
   | B. MACHINE-ASSERTED  (Mode 2 autonomous lane -- OPT-IN, off by     |
   |    default. NOTE: the newer profiler lane defaults this switch      |
   |    ON -- see below.)                                               |
   |                                                                   |
   |   a tenant flips it on (single-actor ^user:, tenant-gated,         |
   |   structurally-valid policy) -> policy sealed into policy_root_hash |
   |       v   the DETERMINISTIC engine mints (never the model, never   |
   |           a human) IFF ALL of:                                     |
   |           - re-derived tier == T1 (ignores any stored tier)        |
   |           - promotion_admissible == True (real gate_context)       |
   |           - >= 2 INDEPENDENT endpoint-pinned authority classes     |
   |             (corroboration -- STRICTER than the human bar)         |
   |           - IDN-exact domain, no cross-domain redirect             |
   |             (look-alike / submitter page / homograph -> no mint)   |
   |           - freshness vs the WORM capture time (no wall-clock)     |
   |       v                                                            |
   |   machine_assertion { asserting_principal: ^system:,               |
   |                       NO reviewer_principal,                       |
   |                       source_origin: machine_asserted }            |
   |   -> project_machine_asserted (own hash lineage; NON-authoritative;|
   |      NOT activatable through the human approval path)              |
   |   -> GET /machine-asserted  (a DISTINCT verb, never under          |
   |      /accepted; opt-in read only)                                  |
   +-------------------------------------------------------------------+

   +-------------------------------------------------------------------+
   | C. NEVER ACCEPTED                                                 |
   |    any FAIL/PENDING, or a contention group with no verifiable      |
   |    candidate -> closed_unverifiable -> mints nothing. Honest gap,  |
   |    surfaced, never fabricated.                                     |
   +-------------------------------------------------------------------+
```

The structural rule that makes B safe: `check_no_system_promotion` still
FORBIDS a `^system:`-minted `verified_candidate` (lane A is impossible for the
machine). Lane B is a DISTINCT contract in a DISTINCT partition -- the machine
can never write into A, and a poisoned source can at worst produce a labeled,
non-authoritative, corroborated B fact that no human-verified consumer reads
unless they opt in.

**Reviewer tiers + the autonomous wall-removal.** How a fact
reaches "accepted" is a server-side `control_mode` policy, set per tenant/scope
(never from the UI):

```text
   control_mode          who accepts a fact              lands in
   -----------------     ---------------------------     ---------------------
   dual   (opt-in)       two distinct ^user: reviewers   accepted partition
   single (default)      one ^user: reviewer             accepted partition
   autonomous (opt-in)   the DETERMINISTIC engine        accepted projection,
                         (no human; the agent still      as a LABELED
                          only proposes)                 machine_accepted list
```

Under `control_mode: autonomous` the review wall is removed: the engine's
`accepted_machine_assertion`s join the accepted projection (covered by
`accepted_projection_hash`, so activation reflects them), each still honestly
`^system:`-provenanced and policy-bound -- never a fabricated human resolution.
A tenant NOT on `autonomous` is byte-identical to before: no such rows exist, so
lane B stays the walled, non-authoritative partition and lane A stays
human-only. `single`/`dual` change only how many humans turn the key, never the
gates -- an inadmissible candidate is still refused fail-closed with one
reviewer exactly as with two.

**The profiler lane (the sleeker agentic builder) -- auto-accept default ON.**
A newer lane (`POST /profiler/runs`) lets the agent author the WHOLE company /
asset / product profile as a `ProfileDraft`. The live author is handed
pre-checked grounded-fact hints so it CITES gathered evidence (with public /
literature escalation tools) rather than flagging inferences, under its own
reasoning-sized budget; trusted code lowers it (per-claim
QA re-verification, a backbone attribution guard, and multi-source
CORROBORATION -- a single claim may cite two independent authorities), then the
SAME autonomous engine accepts. Its acceptance is a switch,
`CONCIERGE_PROFILER_ACCEPTANCE` default `full` (ON); `conservative` narrows to
public-only + tighter freshness, `off` disables it. Default-ON does NOT weaken
the wall: a fact auto-accepts only with >=2 independent endpoint-pinned
authority-class citations + tier T1 + freshness + every gate PASS/NA. A
single-source fact, a pure inference, a `tenant_private` claim, or a
wrong-`entity_type` claim NEVER auto-accepts -- it stays human-reviewable. The
switch chooses how MUCH the engine may auto-accept, never WHETHER the wall holds.

**Cross-authority corroboration + the authority-roots registry.** The ">= 2
independent authority classes" floor is counted over a CONFIG-DRIVEN registry of
endpoint-pinned issuer roots (`tools/server/authority_roots.py`). Absent a config
it falls back to exactly three US roots (fda.gov / clinicaltrials.gov / sec.gov),
so an unconfigured deploy is BYTE-IDENTICAL to before; a server-side config can
add per-source authority classes (`eu_ema`, `ca_hc`, `uk_companies_house`,
`jp_edinet`, `epo`, `us_uspto`, `us_nih_reporter`). This is what lets a non-US
regulator corroborate a US one: a drug approved in both the US and the EU
produces an FDA citation AND an EMA citation on ONE claim -- two DISTINCT
authority classes -> the engine auto-accepts. A single foreign registry alone
stays a reviewable candidate. The floor (`AUTONOMOUS_MIN_CORROBORATION`, default
`2`) is `max`-floored, so a policy config can only RAISE it -- never lower the
bar. (A non-production, local-only env override can drop the constant to `1` to
let a single T1 citation auto-accept; it is a deliberate, opt-in weakening wired
only into the local grants overlay, and with it set the offline suite
intentionally fails.)

### 6. What comes out

```text
   DiscoveryDraft2       reviewable draft; nothing minted
   candidate assertions  lowered, provenance-bearing, queued
   ACCEPTED ledger       gates + human review (control_mode: 1 or 2), or the
                         autonomous engine; the source of truth
   projection           the profile: accepted partition, hash-pinned,
                         exportable as formatted print/PDF, dynamic app view,
                         or exact JSON. Same artifact, two readers -- an
                         internal research/BD map, or a signing client's
                         `onboarding_projection`
   narrative summary     advisory verbal reading aid over the candidate profile
                         (grounded facts + honest gaps); NEVER an accepted record
   cmc floor surface     per-asset candidate CMC workflows; structural,
                         authoritative:false; nothing minted
   machine-asserted      (opt-in) the separate autonomous partition
   audit trail           every decision + ^user: + replay (run_id+seq)
   activation receipt    append-only proof of downstream handoff
```

The one-line mental model: it is a custody machine for facts about pharma
companies. It does an analyst's evidence-gathering, but a fact becomes "accepted"
only under a tenant's `control_mode` policy -- one human reviewer (the default),
two for a regulated onboarding, or, if a tenant deliberately opens it, the
deterministic engine over corroborated authority-pinned evidence with no human at
all. In every case the same fail-closed gates run, the agent only ever proposes,
and the machine can never fake a human sign-off; an engine-accepted fact stays
honestly labeled as machine-asserted right in the projection.

## Mode 2, in detail

Mode 2 lets an LLM agent DRIVE the investigation -- deciding which adapters to
call and chasing the leads it finds -- while structural guardrails and trusted,
ledger-based assembly guarantee it can only ever PROPOSE. The server wraps that
agent in an idempotent, append-only, budget-capped, cancellable run with a live
trace and digest-bound mid-run approvals. What falls out is the SAME inert
`DiscoveryDraft2` as Mode 1: nothing minted.

### M1. Launch -> lifecycle -> worker (the server spine)

```text
   WEB APP                    SERVER (tools/server/)                   WORKER
   =======                    ======================                   ======

   "Investigate               POST /intake/runs  (mode 2)
    Acme Bio"      -------->   Idempotency-Key: <uuid>  (REQUIRED)
                                    |
                                    v
                        +-----------------------------------+
                        | idempotent launch (replay-safe):  |
                        |   key seen + same body -> 202 replay (same run_id)
                        |   key seen + diff body -> 409 conflict
                        |   new key              -> create run, 202
                        +-----------------------------------+
                                    |
                                    v
                        append-only RUN LIFECYCLE (never auto-retry)
                          queued -> running -> ready
                                        \--> failed
                                        \--> cancelled
                                        \--> interrupted
                        terminal is MONOTONIC (once terminal, frozen);
                        a boot sweep-before-claim reclaims orphaned runs.
                                    |
              claim (ONE opt-in lifespan worker) -----------> run_one_claimed()
                                                                 |
                                                 +---------------+---------------+
                                                 | budget preflight (real $ cap) |
                                                 | per-run deadline              |
                                                 | cooperative idempotent cancel |
                                                 +---------------+---------------+
                                                                 |
                                                                 v
                                                        (the agent loop, M2)
```

Required Idempotency-Key makes launch replay-safe; the lifecycle is append-only
and terminal-monotonic (no silent state regressions); a single opt-in in-process
worker matches the stateful single-process backend; spend is preflighted with
partial real charge; cancel is cooperative and idempotent.

### M2. Inside the agent loop (the heart of Mode 2)

```text
                     THE AGENT (LLM, variable autonomy)
    +-------------------------------------------------------------+
    |  latitude:  GUIDED  <  ASSISTED  <  AUTONOMOUS              |
    |  (how many steps it may take before checking in)           |
    +-------------------------------------------------------------+
                          |  agent CHOOSES a tool call
                          v
    +-------------------------------------------------------------+
    |  THE SAME ADAPTERS AS MODE 1, exposed to the agent as tools:  |
    |    CT.gov | CTIS | FDA | EDGAR | GLEIF entity | drug-norm | web |
    +-------------------------------------------------------------+
                          |  every call recorded, NOT trusted
                          v
    +-------------------------------------------------------------+
    |  ToolLedger  (append-only record of what the agent did)     |
    +-------------------------------------------------------------+
                          |
         +----------------+-----------------+
         |  FOUR PURE STRUCTURAL GUARDRAILS |  (code, not prompt;
         |    check_no_minting              |   halt fail-closed)
         |    check_evidence_tool_produced  |
         |    check_no_investigator_pii     |
         |    check_input_no_secrets        |
         |  + a non-removable propose-only  |
         |    base prompt; slug-constrained |
         |    agent flags                   |
         +----------------+-----------------+
                          |
                          v
    TRUSTED ASSEMBLY: the DiscoveryDraft2 is built FROM the ToolLedger by
    code -- NEVER authored by the model. The model's WORDS never become the
    artifact; only its TOOL RESULTS (real adapter evidence) do.
```

The safety pivot: the model proposes tool calls, but the draft is assembled
deterministically from the tool ledger. A wrong, hallucinating, or adversarial
model still cannot write one field into the artifact directly.

Private-company seeds get explicit truth-in-labeling. If EDGAR/GLEIF cannot
anchor the seed to a CIK/LEI-backed legal entity, the draft is marked
`entity_resolution_status=unresolved` with `entity_review_required=true`, not as
a clean blank slate. In ASSISTED/AUTONOMOUS runs, that unresolved anchor can
trigger Tavily/Exa web supplement; any web-derived assets are kept as
low-confidence `unresolved_interventions` flagged `web_derived`, and the entity
status becomes `unverified`. They are review prompts, never confirmed assets or
accepted facts.

### M3. Live observability -- trace, SSE, mid-run approvals

```text
   agent step happens
         |
         v
   trace_investigation.py --> ONE EventLog (station="investigation")
         |                      - strict allow-list of event kinds
         |                      - canonical digests; citable:false
         |                      - RunItem trace (each agent action)
         v
   +---------------------+        SSE (writer never blocks)
   |  EventLog fan-out    | ================================>  WEB live trace
   +---------------------+   useLiveRunEvents() + silent
         |                   polling fallback if SSE drops
         |
         |  agent wants a SENSITIVE tool (mid-run approval)
         v
   +--------------------------------------------------------+
   |  WORM-BEFORE-PAUSE:                                     |
   |   1. write the request to the log (durable first)      |
   |   2. PAUSE the run (holds NO global worker lane)        |
   |   3. HMAC-authenticated RunState carries the ask        |
   +--------------------------------------------------------+
         |
         v  human decides (single-actor, tenant-gated, digest-bound)
    approve --> resume through the NORMAL claim
               (budget re-preflight + deadline re-checked atomically)
    cancel  --> first-write-wins vs approve (no double-action race)
```

The writer never blocks on a slow SSE reader; paused runs hold no global lane;
a decision is digest-bound (you approve EXACTLY what was requested, never a
swapped payload); cancel-vs-approve resolves first-write-wins.

### M4. Where Mode 2 hands off

The run ends with a `DiscoveryDraft2` (`resolution_scope`
`tenant_seeded_transient`): candidate assertions plus proposals, no resolution,
no accepted fields, no minted URNs -- pinned by
`test_nothing_is_minted`. From there it enters the exact same promotion boundary
described above: the airlock lowering, the 13 gates, and the two structurally
isolated doors (HUMAN LANE by default; the opt-in MACHINE LANE only if a tenant
deliberately turns it on). Mode 2 changes HOW candidates are gathered -- never
what is allowed through the wall.

## Onboarding enrichment -- where the two readers diverge

Once a profile is accepted, an optional enrichment step maps it onto Cheiron's
CMC work. This is where the dual use finally shows in the product, not just the
plumbing: **client onboarding ends VISIBLY at the handoff** (the accepted profile
is dispatched downstream; enrichment is an internal/BD capability, not run for a
client scope), while **internal / BD research ends with the enrichment module**
(optional, but this is where it runs) -- a qualified view of which CMC workflows
an asset actually needs, plus a draft BD positioning brief. Which terminal a
scope gets is a SERVER-side `engagement_mode` decision
(`onboarding_client` vs `internal_research`), never something the UI chooses; the
default is the safe client lane.

Enrichment is deliberately **not fully deterministic, but deterministically
grounded**. A pure, content-pinned rubric (`cheiron.cmc.asset_workflow_rubric`)
computes the *candidate floor* -- the reproducible, hash-covered set of workflows
an asset's accepted facts put in scope (the audit denominator). A Mode 2 agent
then INTERPRETS over that floor. It may inspect read-only catalogue context for
floor workflows (`examine_workflows`: title, description, bundle, task families,
anchors, and cross-refs), then select/order what to surface. It cannot expand the
floor: a workflow surfaces as TRACED only if the floor vouches for it, and an
off-floor idea stays an explicit advisory. Trusted assembly adds catalogue
display fields and reuses server facts for every workflow id, fact key, asset
ref, and citation. Every claim in the positioning brief is traced back to a
cited accepted fact; anything unproven is held at PENDING, and a change to the
underlying facts or rubric between launch and read forces fresh grounding. Like
every other output here, the enrichment draft is INERT: it mints nothing, cites
everything, and is human-owned.

Production live mode wires this path through the same investigation worker as
discovery: `CONCIERGE_INVESTIGATION_MODE=live` builds the discovery
`SdkRunner` and enrichment `SdkEnrichmentRunner` together, sharing model
selection, metering, runstate, approval pauses, and policy-store gates.
Autonomous minting is not skipped; the trusted engine still runs after the
inert enrichment draft is stored and only mints when an enabled autonomous
policy covers the accepted enrichment scope.

### Two CMC surfaces, one vocabulary

The CMC floor shows up in **two** places, and they are deliberately distinct
because they read the pipeline at different points:

| | Surface B -- profiler reading surface | Surface A -- Mode 2 enrichment dossier |
|---|---|---|
| Code | `tools/discovery/profiler/cmc_floor.py` -> `reviewer_payload["cmc"]` | `tools/discovery/agentic/enrichment/` -> `EnrichmentDraft` |
| Runs over | the profiler's **candidate** assertions (mid-run, before review) | the **accepted** projection (post-review, Mode 2) |
| Purpose | a structural PREVIEW of what CMC scope the profile would admit, with a derived relevance narrative | an agentic INTERPRETATION + a draft BD positioning brief |
| UI | `web/app/x/screens/dossier/Dossier.tsx` (CMC tab narrative + Overview positioning) | `web/app/components/dossier/CmcNarrativePanel.tsx` |

They are **not** duplicated logic: both compute the floor through the SAME
deterministic JOIN (`pipeline.enrich_floor.compute_candidate_floor`) -- the
profiler folds that computation into its single run rather than shelling out to
a second pipeline. What differs is the trust level (candidate preview vs
accepted interpretation), so merging them would conflate the two. Keeping them
separate is correct; the risk was that they would *present* CMC differently.

That risk is closed by a **shared use-case vocabulary**: both surfaces call
`load_cmc_alignment()` and roll their workflows up into the same lifecycle poles,
so a reviewer sees the same CMC framing in the mid-run preview and the final
dossier.

### CMC use-case alignment (the B1-B4 bundle poles)

The raw floor is a set of `CMC-NNN` ids. Alignment turns it into Cheiron's
commercial CMC framing (the `CMC Workflow Atlas` bundles) so the dossier is
detailed and use-case-shaped, focusing on the two lifecycle ends that carry the
most partner pain:

- **Post-approval pole** (bundles **B1** Propagation Assurance + **B2**
  Commitment Closure): a manufacturing/labeling change, a site transition, a
  multi-market filing fan-out, or an open agency commitment. The assurance is
  that a change propagates coherently across the dossier and every commitment is
  demonstrably discharged. This is post-market CMC management.
- **Pre-filing / readiness pole** (bundle **B3** Conformance / IND-Readiness):
  an approaching IND, NDA, or BLA, or a conformance gap against ICH/FDA grammar.
  The assurance is that the CMC dossier is submission-ready and internally
  consistent before it goes in. This is NDA/BLA readiness support.
- **Full-cycle pole** (bundle **B4** Independence Truth-Pack): reviewer-ready,
  conflict-free evidence spanning both poles for a BD / diligence room.

The authoritative signal is each workflow's own `bundle` field (compiled from the
vault `lifecycle.bundle`); an unbundled workflow falls back to a phase-based
bucketing. Per pole the dossier shows the assurance statement, the named
workflows, the bundle lanes, and each workflow's **regulatory anchors** (ICH
Q12, Q5E, 21 CFR ...), so the CMC section reads as a use-case brief rather than a
workflow list. Alignment mints nothing -- it is a pure, presentational
re-derivation over the content-pinned catalogue.

**How to adjust it (config-driven, no code change).** The bundle->pole map, the
pole labels, the assurance copy, and the pole order are all overridable by a
server-side config, mirroring `authority_roots.py` / `grants.py`. An ABSENT
config falls back to the exact atlas mapping, so an unconfigured deploy is
byte-identical.

```bash
# A file path wins over the inline JSON (same precedence as grants.py).
export CONCIERGE_CMC_ALIGNMENT_CONFIG_PATH=/etc/cheiron/cmc_alignment.json
# ...or inline:
export CONCIERGE_CMC_ALIGNMENT_CONFIG='{
  "poles": {
    "pre_filing": {"label": "Submission readiness", "order": 0}
  },
  "bundles": {"B1": {"pole": "pre_filing"}}
}'
```

A config can rename a pole, move a bundle to a different pole, re-order the poles
in the dossier, rewrite the assurance sentence, or add a new pole; it validates
fail-closed at boot (a bundle pointing at an undefined pole is rejected). This is
the seam to reach for when editing with Codex or any config-first workflow: hand
it `tools/discovery/agentic/enrichment/cmc_alignment.py` (the schema + the atlas
default) and the JSON above, and it can re-shape the CMC framing without touching
the assembler, the profiler, or the frontend. The profiler author's optional
Codex/ChatGPT-subscription mode (`CONCIERGE_PROFILER_CODEX_ENABLED`) is a
separate, orthogonal switch -- it changes who authors the facts, not how CMC is
aligned.

## Quickstart

Backend (Python; the whole suite is offline and deterministic):

```bash
pip install -r requirements.txt
python -m pytest -q                     # full offline suite
python tools/check_integrity.py         # cross-document integrity gate; exit 0 = clean
```

Frontend (the Experience app; mock data by default, no backend needed):

```bash
cd web && npm install
npm run dev                             # http://localhost:5173 -- full journey on DEV mocks
npm test && npm run typecheck && npm run build
```

Full stack via Docker (backend API + Experience app + same-origin proxy; one
command, real backend, live discovery):

```bash
cp deploy/.env.local.example deploy/.env.local   # then set OPENAI_API_KEY inside
docker compose -f deploy/docker-compose.yml -f deploy/docker-compose.local.yml \
  --env-file deploy/.env.local up --build        # -> http://localhost:8080/login
```

Works the same on macOS, Linux, and Windows (Docker Desktop / WSL 2;
PowerShell command variants and the line-ending note live in `DEPLOYMENT.md`
section 2a -- the repo pins LF endings via `.gitattributes`, so no
`autocrlf` configuration is needed). `DEPLOYMENT.md` also covers the
production stack, the full env-var reference, and enabling the live profiler.

Live discovery against real public endpoints is opt-in
(`CHEIRON_LIVE=1 python -m pytest tests/test_discovery_live.py -q`); the
default suite replays captured fixtures. A production frontend build never
serves fabricated data (`CONCIERGE_API_MODE=http` selects the real API).

### API keys: what goes where

Everything model-backed runs on OpenAI by default (`OPENAI_API_KEY`): the
Mode-2 coordination agent and the narrative lane on `gpt-5.6-terra`, the
extraction and profiler-author lanes on the cheaper `gpt-5.6-luna` -- all
alterable per lane in the Settings page or via env
(`docs/runtime-model-settings.md` has the full matrix). Keys are supplied one
of two ways, and BOTH work for every provider:

1. **Environment / `.env` files.** Local: `deploy/.env.local` (from
   `.env.local.example`); production: `deploy/.env` (from `.env.example`).
   Direct local Python startup (`deploy.serve_local`) also loads root `.env` /
   `.env.local`. Keys are only ever referenced as `secret_ref` pointers
   (`env:NAME`), never inlined in config or settings payloads.
2. **The in-app Settings page** (masked, admin-gated, never echoed). A UI-set
   key is stored server-side (0600) and takes PRECEDENCE over the env
   credential -- for the model lanes AND the source adapters -- so a UI key
   alone can activate an otherwise-inert keyed source with no env var and no
   restart.

| Key | Enables | Without it |
| --- | --- | --- |
| `OPENAI_API_KEY` | every model lane (Mode-2 agent, extraction, QA, profiler author, narrator) | no model-backed work (deterministic Mode 1 still runs); alternatively a Codex/ChatGPT subscription session can author profiler runs (opt-in) |
| `OPENROUTER_API_KEY` | optional OpenRouter swarm presets (extraction/QC) | OpenAI-only presets |
| `TAVILY_API_KEY` / `EXA_API_KEY` | web supplement (private-company Mode 2) + profiler web retrieval | registry-only discovery; no web evidence |
| OpenFDA, NCBI keys | higher rate limits on already-free sources | same data, throttled |
| PatentsView key | the patents evidence lane | lane inert + unoffered |
| Companies House / EDINET keys | UK/JP corporate identity adapters | adapters inert (no calls) |

All public registries (ClinicalTrials.gov, CTIS, OpenFDA, EMA, Health Canada,
EDGAR, GLEIF, ChEMBL, PubMed/Crossref/OpenAlex) are keyless. See
`DEPLOYMENT.md` for the full env-var reference and the Settings-page key
handling.

## Layout

```text
contracts/   JSON Schema (Draft 2020-12) contracts; _defs.schema.json is the shared $defs library
bundles/     compiled reference dimensions (cmc + asset-profile expectations) + discovery/pricing
             seeds; bundles/cmc/compiled_registry.json is the pinned predicate registry
specs/       structural-invariants, semantic-gates, promotion-and-engine, structured-outputs, policy seeds
tools/       the runtime: canonical.py (determinism), check_integrity.py (CI gate), and packages --
             discovery/ (source adapters + draft pipeline + agentic mode + profiler/ the sleeker
             agentic profile builder: the agent authors the whole profile, trusted lowering +
             per-citation QA + backbone guard + multi-source corroboration -> auto-accept),
             reconcile/ (evidence -> reviewed ledger), semantic_validators/ (13 gates,
             fail-closed promotion), retrievers/ (evidence-only web search),
             provider_runtime/ (metered model calls), cmc_etl/ (reference dimensions),
             server/ (HTTP read-model + dual-control action API + profiler_run / profiler_acceptance)
web/         the Experience app (TanStack Start + Mantine + Motion). app/x/ IS the
             app -- the /x Continuous Instrument stage (compose/running/resolution/
             dossier, live SSE rail, The Line, Settings; ~15k lines, self-contained);
             app/routes/ is the retired station shell (kept only for /login, the /x
             mount, and a few /_app operator panels). + server.mjs (Node serve adapter)
deploy/      Docker stack (local overlay + production/Dokploy base) + serve_local.py / serve_api.py
tests/       offline suite: harness, vector corpora, integrity + acceptance sweeps, fixtures
docs/        index (docs/README.md), architecture, runtime internals, contract
             inventory, model settings, roadmap, and design/ (living design records)
CHANGELOG.md, DEPLOYMENT.md   what changed; how to run it in production
```

## Status

The full pipeline is built and green (offline gates: Python suite + integrity +
mypy + ruff; vitest + tsc + vite build):

- **Runtime core**: contracts, reference dimensions, provider runtime, retrievers,
  reconcile, 13 semantic gates + fail-closed promotion.
- **Discovery**: Mode 1 (deterministic sweep) + Mode 2 (agentic investigation,
  launchable from the app with SSE live trace, mid-run approvals, and bounded
  worker concurrency). Both modes emit the same no-mint `DiscoveryDraft2`.
  Registry sources: ClinicalTrials.gov (US) + CTIS/euclinicaltrials.eu (EU,
  all trials mandatory from Jan 2023); legacy EUCTR / ANZCTR / ISRCTN covered
  via domain-targeted web supplement queries (transient tier).
- **Experience app** -- the `/x` Continuous Instrument (ONE morphing stage:
  compose -> running -> resolution -> dossier), live against the real API. The
  running rail is driven by REAL profiler phase events over SSE
  (`useProfilerStream`, never a timer); a run is cancellable and streams bounded,
  no-mint mid-run interim candidate facts; the deep tabbed Dossier exports a
  self-contained print/PDF document. It renders the seven-station chain of custody
  (Assembly ... Memory) as the conceptual custody model, plus The Line and
  Settings, and shows autonomous engine-accepted facts as a DISTINCT,
  non-authoritative machine partition (never merged with the human-accepted set).
  The server stamps reviewer identity; the client holds none. (The earlier
  seven-route station app is retired in favor of the `/x` stage.)
- **In-app model + credential settings**: an operator stores any of NINE provider
  API keys server-side (OpenAI, OpenRouter + Tavily, Exa, OpenFDA, NCBI,
  PatentsView, Companies House, EDINET; masked-only, never echoed to the browser),
  with store-first precedence over env so a UI key alone can activate a keyed
  source, and picks the models for four roles -- agent, extraction, QA, and the
  writing / narrative lane -- via presets.
- **Derived reading aids** (advisory, never accepted): a compiled profile also
  emits a narrative summary from the writing lane (grounded facts + honest gaps,
  stamped advisory) and a compact per-asset CMC candidate-workflow surface
  (structural, `authoritative: false`). Neither mints anything. The headline
  additionally surfaces the completeness roll-up ("N of M expected attributes
  unevidenced", amber) so a thin profile explains itself at a glance.
- **Small / pre-approval companies still yield a substantive reviewable
  profile**: unresolved-but-real assets ground indication(s) and NCT id per
  trial, plus ONE lead trial phase -- the asset's max stage across its trials
  (`asset:has_trial_phase` is registry cardinality one, so a multi-trial asset
  no longer emits colliding phase candidates), from the CT.gov records that name
  them (single-authority, reviewable candidates). A derived, advisory per-trial
  surface (`reviewer_payload["trials"]`: `{nct_id, phase, indication}` grouped by
  asset) lets the dossier show each trial's OWN phase and indication without
  minting anything. For an asset that is a **reformulation of a known molecule**
  (e.g. RT234 = inhaled vardenafil), the bare active ingredient is recovered from
  the CT.gov formulation string (`tools/discovery/pharm_vocab.py`, conservative
  and non-fuzzy) and re-resolved through drugnorm, so its ChEMBL
  mechanism/target/modality become groundable (bound to the molecule, a
  single-authority reviewable candidate) where the research code alone never
  reached them; the formulation's `route_of_administration` (e.g. inhalation)
  grounds on the same trial record. A typed `asset:has_active_ingredient` edge
  then LINKS the formulation to that molecule in the ledger (grounded on the
  CT.gov span that names both), and the dossier's TARGETS tab surfaces the
  formulation -> molecule -> mechanism chain as an "Active ingredients" block
  (also in the print/export). The same typed vocabulary keeps a
  dosage-form/route/delivery-device string (e.g. "dry powder inhaler") from being
  mistaken for a molecular modality. The author additionally enriches expected
  attributes no
  authority covers by citing third-party sources it actually read -- the engine
  labels those claims inferred, human-review-only, never auto-accepted.
- **Reviewer tiers** (`control_mode` policy, per tenant/scope, never the UI):
  `single` (one `^user:` reviewer -- the default), `dual` (two distinct reviewers --
  regulated onboarding), `autonomous` (deterministic engine, no human -- opt-in).
- **Backend API compliance features**: resolver V1 (four-tier entity resolution,
  ambiguity surfaced as COLLISION); batch review (all-or-nothing, contention group,
  cumulative simulation on both votes); gate visibility split (`reason_code`);
  ledger tamper-evidence (per-row hash chain + MAC-authenticated anchors);
  retention / crypto-shredding (born-encrypted PII payloads, dual-control
  record-first shred); activation-ack ingest (HMAC-verified machine route);
  policy-version binding (`policy_root_hash` in the decision snapshot).
- **Autonomous acceptance lane** (opt-in, off by default): under `control_mode:
  autonomous`, the deterministic engine auto-mints fully-gate-cleared, corroborated,
  endpoint-pinned-authority T1 facts into a SEPARATE, non-authoritative,
  labeled partition. The human-verified accepted record is byte-unchanged.
- **Profiler lane** (the sleeker agentic builder, auto-accept default ON): the
  agent authors the whole company/asset/product `ProfileDraft` from pre-checked
  grounded-fact hints; trusted lowering (per-claim QA, backbone attribution guard,
  multi-source corroboration) feeds the SAME autonomous engine. Auto-accept is the
  `CONCIERGE_PROFILER_ACCEPTANCE` switch (`full` default / `conservative` / `off`);
  the >= 2-authority + T1 + freshness + all-gates-PASS floor is unchanged.
- **Non-US adapters + authority-roots registry**: EMA + Health Canada (keyless,
  live-verified) and UK Companies House + JP EDINET (keyed) as first-class sources,
  plus a config-driven registry of endpoint-pinned issuer roots
  (`eu_ema`/`ca_hc`/`uk_companies_house`/`jp_edinet`/`epo`/`us_uspto`/
  `us_nih_reporter`) the engine counts distinct authority classes over. Absent a
  config it is byte-identical to the three US roots; a non-US regulator can then
  corroborate a US one to reach the auto-accept floor.
- **Honest cost accounting**: verified provider rates, true-vendor attribution
  (Tavily/Exa search spend metered to the real vendor, not a placeholder),
  cached-token discounts, metered web-supplement fan-out, and no $0 settles.
- **Campaign coverage census** (Phase 1, advisory): a detected-vs-profiled
  `CoverageCensus` derived from the run's own state, surfaced in the reviewer
  payload and run flags (`coverage_truncated`). Mints nothing; Phases 2-5 deferred.
- **Profiler on a ChatGPT/Codex subscription** (opt-in, off by default,
  server-gated): a UI-selectable auth mode that authors on a Codex OAuth session
  instead of an API key (proven live end to end). Not `control_mode`; weakens no
  acceptance invariant.
- **Deploy stack**: portable `docker compose` with a local-live overlay and a
  strict production/Dokploy base (backend + app + same-origin proxy), plus the
  Node serve adapter (`npm start`). Local keeps one-click auth while live
  discovery and live OpenAI-backed Mode 2 run when credentials are present.
  Tavily/Exa keys enable private-company web supplement, and direct local Python
  startup loads `.env`/`deploy/.env*`/root `.env.local` with process env taking
  priority. Model provider is OpenAI-compatible, not OpenAI-locked. See
  `DEPLOYMENT.md`.
- **Advisory asset-profile rubric**: a content-pinned reference dimension scoring
  a pharma profile for coverage of the factual fields a launch-relevant record
  should carry.

Open items: governance surfaces (policy lifecycle, reviewer MFA, supply chain,
break-glass) remain future work. The SQLite-backed store and campaign-mode
Phases 2-5 are designed but not yet wired (design records under `docs/`). The
profiler's ChatGPT/Codex-subscription author mode rides an undocumented private
endpoint on a hardcoded client id (a ToS gray area), so it stays opt-in and off
by default. Mode 2's Codex-CLI leg is still API-key only (the sanctioned Codex
client is exposed to the profiler lane, not the Mode-2 agent).

## The guarantees, in one place

1. **No auto-promotion (except by explicit policy).** The agent emits proposals;
   humans mint -- except under a tenant's `control_mode: autonomous` policy, where
   the DETERMINISTIC engine (never the model) accepts fully-gate-cleared facts
   into a labeled, distinctly-provenanced set. `check_no_system_promotion` still
   forbids a machine from faking a human sign-off in every tier. Enforced by
   contract shape and mirrored by an integrity gate.
2. **Reviewer tiers (`control_mode`).** How a proposed-to-accepted crossing is
   authorized is a server-side policy per tenant/scope, never the UI register:
   `single` (one reviewer -- the default), `dual` (two distinct, independently-
   authorized reviewers -- regulated onboarding), or `autonomous` (the engine, no
   human). The server, never the client, stamps the reviewer; a single reviewer
   runs the SAME fail-closed gates as two.
3. **Register is a grant, not a query-string authority.** A request may ask for
   `register=internal`, but every run read, including legacy
   `/reconcile/runs/{id}`, resolves the effective register server-side from the
   authenticated session. Unauthorized asks fail closed to the client register,
   so operator benches and instrument rows never depend on client chrome state.
4. **Run metadata is kind-scoped.** `GET /runs/{id}` reads run headers from
   `run` rows, with the documented `discovery_draft` fallback for lowered runs.
   Inert enrichment drafts that share a `record_id` cannot shadow status,
   scope, or semantic-manifest fields.
5. **Pending is never a pass.** Unknown gate, missing input, or thrown
   validator all resolve to `PENDING_VALIDATOR`, which blocks promotion.
6. **No authority laundering.** External evidence cannot back a
   tenant-private claim; web trust classes are allow-listed at label
   boundaries; human confirmation can only downgrade trust.
7. **Determinism.** RFC 8785 canonicalization + SHA-256; injected clocks; no
   wall-clock or randomness in the core; golden-replay idempotency.
8. **Secrets never inline.** `secret_ref` pointers only; masked at every
   boundary; no token ever reaches the browser.
9. **Evidence-only retrieval.** Web search produces WORM evidence artifacts
   at the post-redirect URL; snippets are non-citable; retrieval never
   creates an assertion.
10. **Tamper-evidence.** The append-only server store and event log are
   hash-chained per row with a MAC-authenticated anchor whose key lives
   outside the writer's trust domain; the integrity gate verifies the chain
   and can pin to an externally held head.
11. **Policy-version binding.** The promotion decision content-addresses the
   actual governing policy bundle (`policy_root_hash`); a policy change between
   votes (or before a single vote) forces a fresh re-vote.
12. **Crypto-shredding retention.** PII evidence payloads are born encrypted
    outside the hash-chained ledger; a dual-control record-first shred
    destroys the key, and any accepted claim citing a shredded artifact
    fails closed on recompute.

## Going deeper

- **Runtime internals** (contracts, reference dimensions, provider runtime,
  retrievers, reconciliation, semantic gates, discovery modes, backend API,
  frontend): `docs/runtime-internals.md`.
- **Architecture** (macro pipeline + micro component views, shipped/planned
  tagged): `docs/architecture.md`.
- **Contract inventory**: `docs/contracts-inventory.md`.
- **Docs index + roadmap** (what each document covers; designed-but-unbuilt
  work): `docs/README.md`, `docs/roadmap.md`.
- **Design records** (the experience/frontend specs still in force, the
  campaign-mode and SQLite-store designs, and the executed plans whose
  deferred phases the roadmap tracks): `docs/design/`.
- **Frontend dev guide**: `web/README.md`.
- **Agent working guidance** (invariants, constraints, commands): `CLAUDE.md`.

---

Developed by Cheiron. Copyright (c) 2026 Cheiron. All rights reserved.
Proprietary and confidential -- see `LICENSE`.
