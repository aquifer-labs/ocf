<!-- SPDX-License-Identifier: CC-BY-4.0 -->

# Open Cognitive Format (OCF) — Specification v0.2.1

> Every existing format stores facts. None standardizes what an agent holds in force right now — a
> bounded, schema-governed working set with the governance trail that explains why each entry was
> admitted or rejected. OCF is that missing layer: a portable snapshot of committed working context
> plus its qualify log, so any runtime can *resume* rather than re-retrieve.

OCF standardizes **only** the committed-working-state layer. It *references* the memory **unit**
layer (facts/records) maintained by other formats (PAM, AMP, OAMP, files) rather than redefining it.

## OCF as the hard-state layer

Protocol taxonomies for agents mostly cover transport, discovery, resource exposure, tool invocation,
and agent-to-agent messaging. They generally leave persistent committed state outside their contract:
the bounded working set that is in force, who wrote it, how it is partitioned, and the governance trail
that made it valid. OCF is the format for that hard-state layer.

OCF is therefore not a competitor to MCP, A2A, ACP, or similar protocols. It composes with them: a
message protocol can discover, transmit, hydrate, or mutate an OCF bundle, while OCF defines the
portable state payload beneath the message layer. The boundary is intentional: protocols move requests
and resources; OCF serializes committed, governed state.

## Bundle

An OCF bundle is a directory:

```
<name>.ocf/
  manifest.json     # required — what this is + which unit layer it composes with
  schema.json       # required — the typed slot contract (the ACC S_CCS)
  snapshot.json     # required — the committed working state
  qualify.jsonl     # optional — admit/reject governance log
  receipts.jsonl    # optional — subagent lifecycle receipts (spawn / return)
```

JSON Schemas for each file live in [`schema/`](schema/).

## 1. Manifest — `manifest.json`

| field | type | req | notes |
|---|---|:--:|---|
| `ocf_version` | string | ✓ | `0.2` for bundles using multi-writer or v0.2.1 optional fields; `0.1` bundles remain valid with defaults; readers accept the same major version |
| `okf_version` | string |  | optional Open Knowledge Format (OKF) specification version aligned with this bundle (e.g. `0.3`) |
| `agent_id` | string |  | producer id |
| `created` | date-time | ✓ | RFC 3339 |
| `default_namespace` | string |  | namespace/project inherited by entries that omit `namespace`; default `shared` |
| `unit_source` | string | ✓ | `inline`, or the unit layer referenced: `pam` / `amp` / `oamp` / `artesian` / `files` |
| `unit_refs` | string[] |  | references into the unit store (when not `inline`) |
| `receipts_finalized` | boolean |  | `true` declares a completed receipt run. Default `false` permits pending returns. |
| `session` | object |  | optional work-session identity for cross-agent handoff — `{ session_id, task_id, task_ref?, user_id, handed_off_from }` (see [Cross-agent session handoff](#cross-agent-session-handoff) and [Work-item correlation](#work-item-correlation)) |

## 2. Schema Declaration — `schema.json`

The contract between the compressor that writes the state and the reasoner that reads it (the ACC
`S_CCS`). It lets a runtime validate compatibility **before** import.

| field | type | req | notes |
|---|---|:--:|---|
| `ocf_version` | string | ✓ |  |
| `slots` | object[] | ✓ | each `{ name, description? }` — the typed slots, in render order |
| `budget_tokens` | integer | ✓ | saturation bound |
| `eviction` | string |  | `lowest-score` \| `oldest` \| `manual` |

## 3. Working Snapshot — `snapshot.json`

The bounded, schema-governed committed state. Each entry is one committed unit, filed into a slot.

| field | type | req | notes |
|---|---|:--:|---|
| `budget_tokens` | integer | ✓ | must match the schema |
| `token_count` | integer | ✓ | sum of entry tokens, at most `budget_tokens` |
| `saturation` | number |  | `token_count / budget_tokens` |
| `entries[]` | object | ✓ | committed entries |

Each entry:

| field | type | req | notes |
|---|---|:--:|---|
| `id` | string | ✓ | stable within the bundle |
| `slot` | string | ✓ | one of the schema slots |
| `namespace` | string |  | project/partition key; default `manifest.default_namespace`, else `shared` |
| `version` | integer |  | monotonic per-record optimistic-lock counter; default `1` |
| `author_id` | string |  | writer provenance, separate from `agent_id`, session ids, routing keys, or namespace |
| `access_list` | string[] |  | additional namespace/user principals allowed to read; default `[]` |
| `content` | string | ✓ | may be empty when `resolution = pointer` |
| `tokens` | integer | ✓ |  |
| `score` | number | ✓ | committed value (drives eviction) |
| `resolution` | string |  | `full` \| `compressed` \| `pointer` (default `full`) |
| `unit_ref` | string |  | reference into the unit layer |
| `committed_at` | date-time | ✓ |  |
| `last_access` | date-time |  | last time this entry was retrieved — drives recency decay |
| `access_count` | integer |  | times retrieved — reinforcement signal that resists decay/eviction |
| `retrieval_strength` | number |  | soft-dampening multiplier applied to `score` **at retrieval** (default `1.0`); decay lowers it and access raises it, **without** mutating the committed `score` (storage ≠ retrieval strength) |
| `state` | string |  | `active` (default) \| `archived` — archived entries are retained and still `unit_ref`-resolvable, but excluded from default retrieval until restored |
| `task_ref` | string |  | optional canonical work-item key (`<provider>:<key>`) associated with this entry (see [Work-item correlation](#work-item-correlation)) |

### Multi-writer state

OCF records enough hard-state metadata for shared stores without turning the format into a locking
service.

- **Namespace.** The effective namespace of an entry is `entry.namespace`, else
  `manifest.default_namespace`, else `shared`. The namespace is the project/partition key. Default
  recall for a request in namespace `N` is `N ∪ shared`: return entries whose effective namespace is
  `N`, entries whose effective namespace is `shared`, and entries whose `access_list` explicitly names
  the requesting namespace or principal. This matches database-level security patterns where the
  query policy is "visible to my namespace plus shared records."
- **Author.** `author_id` records who authored the state change. It is provenance, not an addressing
  key; it must survive handoff even when `agent_id` or orchestration changes.
- **Version.** `version` is a monotonic counter for the current entry identified by
  `(effective namespace, id)`. Omitted `version` means `1`, so existing bundles import unchanged.
  A snapshot MUST contain at most one current committed entry for each `(effective namespace, id)`.

Optimistic-lock conflict rule:

1. A writer that updates an existing entry MUST supply the version it read.
2. The write is accepted only when the supplied version equals the current committed `version`; the
   committed replacement increments `version` by one.
3. If the supplied version is stale, the runtime MUST NOT silently overwrite the current entry. It
   either rejects the write and appends a `qualify.jsonl` rejection with the expected/current versions,
   or performs an explicit merge/supersede and logs that decision in `qualify.jsonl`.

Example stale-write trace:

```json
{
  "id": "decision-db",
  "slot": "decision",
  "namespace": "project-alpha",
  "version": 3,
  "author_id": "alice",
  "content": "Use sqlite-vec for the local prototype.",
  "tokens": 8,
  "score": 0.83,
  "committed_at": "2026-06-29T09:00:00Z"
}
```

If another writer read version `2` and tries to overwrite this record, the stale attempt is rejected:

```json
{
  "ts": "2026-06-29T09:05:00Z",
  "record_id": "decision-db",
  "namespace": "project-alpha",
  "author_id": "bob",
  "unit_ref": "inline://attempt-db",
  "admitted": false,
  "decision": "reject",
  "expected_version": 2,
  "actual_version": 3,
  "slot": null,
  "score": 0.0,
  "reason": "stale version (expected 2, current 3)"
}
```

### Strict boundary-isolation profile

A runtime using this profile MUST limit recall and hydration to entries allowed by both the
default visibility rules (`N ∪ shared` plus `access_list`) and the local host's resolved scope
(`ResolvedScope`). A receiving host applies its own resolved scope during handoff.

### Work-item correlation

OCF v0.2.1 defines optional, additive carriage for linking committed working state to an external or
local work item (`WorkItemKey`) without changing session addressing or breaking v0.1/v0.2.0 bundles:

- **Canonical form (`task_ref`).** When present on `manifest.session.task_ref` or
  `snapshot.entries[].task_ref`, `task_ref` uses the canonical `<provider>:<key>` form (for example
  `jira:OKDWH-17540`, `local:T-001`, or `github:org/repo#42`) with a non-empty provider without colons
  or whitespace, a separator colon, and a non-empty non-whitespace key. Omitting `task_ref` leaves
  existing bundles valid and unchanged.
- **Qualified identity.** Inside a scoped store, a work item is qualified by the tuple
  `(collection, resolved_scope, canonical_task_ref)`. `task_ref` is a correlation key, not an
  access-control override: entries carrying the same `task_ref` in different collections or
  `ResolvedScope` boundaries remain distinct and still obey namespace and strict boundary-isolation
  rules.
- **Edge separation (`part_of` vs `evidenced_by`).** Runtimes that emit relational metadata SHOULD
  keep Layer 1 structural membership (`part_of`, e.g. an entry belonging to a task or work item)
  distinct from external evidence pointers (`evidenced_by`, e.g. logs, commits, transcripts, or
  artifacts). Do not conflate external provenance citations with structural task membership.
- **Extension preservation.** Consumers MUST preserve `task_ref`, `okf_version`, `work_item_key`, and
  any other unknown extension keys when rewriting bundles (see
  [Permissive consumption](#permissive-consumption)).

## 4. Qualify Log — `qualify.jsonl`

One JSON object per line, appended in order — the governance trail. It records **admitted and
rejected** decisions, so an importer trusts the right thing and can see what was considered.

| field | type | req | notes |
|---|---|:--:|---|
| `ts` | date-time | ✓ |  |
| `record_id` | string |  | snapshot entry id affected by this decision, when known |
| `namespace` | string |  | effective namespace affected by this decision |
| `author_id` | string |  | writer responsible for the attempted or committed decision |
| `unit_ref` | string | ✓ | the unit considered |
| `admitted` | boolean | ✓ | whether the unit is in force after this decision |
| `decision` | string |  | the governance action: `admit` \| `reject` \| `promote` \| `merge` \| `supersede` \| `decay` \| `archive` \| `evict` (defaults to `admit`/`reject` per `admitted` when absent) |
| `expected_version` | integer |  | version supplied by an optimistic-lock writer |
| `actual_version` | integer |  | current version observed by the runtime |
| `result_version` | integer |  | version committed by an accepted merge/supersede |
| `slot` | string\|null |  | the slot it was filed into (`null` if rejected/evicted) |
| `score` | number | ✓ |  |
| `reason` | string |  | e.g. `qualified`, `below relevance threshold (0.18 < 0.20)`, `redundant`, `superseded by <id>`, `decayed (retrieval_strength 0.22)`, `archived (LRU, unused 90d)`, `evicted (budget saturated)` |

The qualify log records **admission and removal alike** — every decay-driven archive, supersession, and
eviction is appended with its `decision` and `reason`, so *forgetting is as explainable and portable as
remembering*. A runtime SHOULD never silently drop a committed unit without a qualify entry.

## 5. Lifecycle Receipts — `receipts.jsonl`

The qualify log governs what enters one agent's context. `receipts.jsonl` governs the **membrane
between a parent loop and its subagents** — the layer every orchestrator leaves as freeform prose:
what a child received, what it was allowed to spend, why it stopped, and what came back. One JSON
object per line, appended in order, two record kinds.

A **spawn receipt** is written *before* the child starts; a child without a spawn receipt does not
run (fail-closed). A **return receipt** is terminal; spawn acknowledgment and completion are
distinct events (*ack ≠ completion*) — only a return receipt carries a `stop_reason`.

Each `receipt_id` MUST be unique across both record kinds within the run. A spawn's `parent`
MUST be `root` or refer to a spawn receipt in the same log. A return MUST appear after its spawn in
log order. Each spawn may have at most one return, and each MUST have exactly one when
`manifest.receipts_finalized` is `true`. Live runs may contain spawns awaiting a return.

### Spawn record

| field | type | req | notes |
|---|---|:--:|---|
| `kind` | string | ✓ | `spawn` |
| `receipt_id` | string | ✓ | run-scoped, monotonic (e.g. `rc_<run>_<seq>`) |
| `ts` | date-time | ✓ |  |
| `parent` | string | ✓ | `receipt_id` of the parent's spawn record, or `root` |
| `role` | string |  | e.g. `worker`, `reviewer`, `judge` |
| `harness` | string |  | e.g. `claude-code`, `codex`, `opencode` |
| `model` | string |  | resolved model id |
| `task_boundary` | string | ✓ | one-sentence contract of what the child owns |
| `budget` | object | ✓ | envelope: `{ max_tokens?, max_tool_calls?, max_wall_time_ms?, max_cost_usd? }` — at least one dimension |
| `tool_allowlist` | string[] |  | tools the child may call; arity counts against the parent's tool budget |
| `schema_hash` | string |  | pins the return-payload schema the child must satisfy |

### Return record

| field | type | req | notes |
|---|---|:--:|---|
| `kind` | string | ✓ | `return` |
| `receipt_id` | string | ✓ | run-scoped, monotonic |
| `ts` | date-time | ✓ |  |
| `spawn_ref` | string | ✓ | `receipt_id` of the preceding spawn record |
| `stop_reason` | string | ✓ | `done` \| `budget_tokens` \| `budget_tool_calls` \| `budget_time` \| `budget_cost` \| `gate_rejected` \| `error` \| `killed` |
| `consumed` | object | ✓ | actuals in the same dimensions as the spawn `budget` |
| `distilled` | object |  | `{ tokens, ref }` — what the parent actually received |
| `artifacts` | object[] |  | typed payloads the child returned, ACP-shaped parts (see below) |
| `trace_ref` | string |  | the child's full trace, addressable — never inlined into the parent |
| `gate` | object |  | distillation-gate decision: `{ admitted, reason? }` — typed, never silent |

Each artifact mirrors the [ACP](https://agentcommunicationprotocol.dev) message-part model, so a
receipt can carry code, diffs, and structured data without wrapping them in prose:

| field | type | req | notes |
|---|---|:--:|---|
| `name` | string | ✓ | what promotes a part to an artifact (per ACP) |
| `content_type` | string | ✓ | RFC 6838 MIME type, e.g. `text/x-diff`, `application/json` |
| `content` | string |  | inline payload — exactly one of `content` / `content_url` |
| `content_url` | string |  | addressable payload — exactly one of `content` / `content_url` |
| `content_encoding` | string |  | `plain` (default) \| `base64` |
| `metadata` | object |  |  |

### Budget composition

- **Fail-closed entry condition.** A declared budget envelope is what *authorizes* autonomous
  execution; a runtime MUST NOT start a child whose spawn record or budget is missing.
- **Composition down the tree.** For every dimension both declare, the sum of the children's
  budgets MUST NOT exceed the parent's budget: `Σ child.budget[d] ≤ parent.budget[d]`.
- **Reconciliation.** `consumed` SHOULD NOT exceed the spawn budget in any dimension; a runtime
  that lets a child overrun MUST still record the true `consumed` and a budget-typed
  `stop_reason` — the receipt reports reality, not the plan.
- **Tool-arity is a budget.** `tool_allowlist` length is a governed dimension like tokens; parents
  allocate tool slots downward the same way.

### Distillation

The parent sees the **distilled** result by default; the child's full trace stays addressable via
`trace_ref` (a context firewall). The gate decision that admitted or rejected the distilled result
into the parent's context is recorded on the return record — and when the parent commits it, that
admission also appears in the parent's own `qualify.jsonl`, closing the loop between the fleet
layer and the context layer.

Gate decisions SHOULD rest on deterministic validation (schema conformance, budget arithmetic,
verifiable checks) or explicit human escalation — **not** on multi-model agreement alone:
correlated model errors make ensemble consensus look like confidence when it is not
("Consensus is Not Verification", [arXiv:2603.06612](https://arxiv.org/abs/2603.06612)).

### Carrying receipts over agent protocols

OCF is a governance layer over existing agent protocols, not a new wire protocol. Over
[A2A](https://a2a-protocol.org), a runtime advertises receipt support as a standard opt-in
extension in `AgentCard.capabilities.extensions`:

```json
{
  "uri": "https://aquifer-labs.github.io/ocf/extensions/receipts/v1",
  "description": "OCF lifecycle receipts: spawn/return records, budget envelopes, distillation-gate results",
  "required": false
}
```

`required: false` keeps non-OCF-aware A2A clients interoperating unchanged; MCP tools can expose a
bundle (including `receipts.jsonl`) as a resource. The governance-protocols survey
([arXiv:2606.31498](https://arxiv.org/abs/2606.31498)) finds audit/replay support across MCP, A2A,
ACP, ANP, and ERC-8004 to be substrate-inherited at best and concludes that *"agent community
governance is a missing architectural layer, not a missing feature within existing protocols"* —
receipts and the qualify log are that layer's state: receipts instantiate **G1 Membership** (a
spawn record admits a subagent with a role and budget) and **G6 Audit/replay** (append-only
records enabling deterministic reconstruction); the qualify log instantiates **G4 Dissent
preservation** (rejected candidates are retained with reasons, never silently dropped) and its
human review paths **G5 Human escalation**.

### Reference implementation

[OpenHavn](https://github.com/aquifer-labs/openhavn) — the fleet governor that writes and enforces
these receipts, embedding Artesian as the per-loop context governor.

## Aging, decay & eviction

A long-running store accumulates stale, redundant, and unused entries. OCF separates **storage strength**
from **retrieval strength** (a cognitive-memory distinction): an entry is not deleted just because it is
old — its *accessibility* is dampened, and only a deliberate, logged decision removes it.

- **Recency decay.** A runtime SHOULD derive each entry's `retrieval_strength` from `last_access` and
  `access_count` — e.g. an exponential `e^(-λ·Δt)` on time-since-last-access, bounded below, with a boost
  per access — and rank by `score · retrieval_strength` at retrieval. Decay never mutates the committed
  `score`; it only changes what surfaces first. Each retrieval updates `last_access` / `access_count`.
- **Write-time reconciliation.** When a new unit is semantically close to an existing entry, the runtime
  reconciles instead of duplicating: `admit` (new) · `merge` (fold in) · `supersede` (replace a
  contradicted entry, keeping a pointer to the prior) · `noop`. The chosen action is logged in qualify.
- **Eviction.** When the budget saturates or a policy fires (`oldest` · `lowest-score` · lowest
  `retrieval_strength` (LRU) · TTL · low salience), entries are first **soft-archived** (`state =
  archived`, retained and still `unit_ref`-resolvable) before any hard delete — so an evicted entry can
  be restored and the decision is reversible. Hard deletion is a separate, explicit step.
- **Governance.** Every decay-archive, supersession, and eviction is appended to `qualify.jsonl`. Aging is
  a *logged, reviewable, portable* part of the standard — not a silent background mutation of a private store.

## Dreams (offline consolidation)

A **dream** is an offline pass that reorganizes a store into a cleaner one: duplicates merged,
stale/contradicted entries replaced with the latest value, latent patterns surfaced as new entries, and
unused entries decayed or archived. OCF standardizes the dream as a **bundle-to-bundle** operation:

- **Inputs:** one existing OCF bundle (the committed state) plus zero or more session transcripts /
  short-term signal sources (referenced; redacted as needed).
- **Output:** a **new** OCF bundle. The input is **never mutated** — the output is reviewed and then
  *adopted* (attached to future sessions in place of, or alongside, the input) or *discarded*. This
  review-then-adopt gate is mandatory; a dream never silently overwrites the live store.
- **Promotion ranking** SHOULD weight multiple signals — frequency, relevance, query diversity, recency,
  consolidation, conceptual richness — against thresholds before an entry is admitted to the output.
- **Governance:** every promote / merge / drop / supersede / decay decision the dream makes is recorded in
  the output bundle's `qualify.jsonl`. The dream's reasoning travels *with* the result, in the open format
  — not locked inside a vendor pipeline or a free-text diary. Any other runtime can adopt or re-process it.
- A dream MAY also emit a human-readable narrative (a "dream diary") as a separate artifact for review; the
  diary never feeds promotion decisions.

Run dreams on a schedule (e.g. nightly), on demand, or at a compaction boundary.

## Compatibility & resume

- A runtime MAY refuse an import when `schema.json` is incompatible with its own slots or budget.
- Entries in `snapshot.json` are already qualified; on import a runtime SHOULD restore them without
  re-qualifying.
- `qualify.jsonl` is advisory: it explains the snapshot but is not required to reconstruct it.

### Permissive consumption

OCF follows the same consumption discipline that keeps knowledge-bundle formats interoperable
(cf. OKF's conformance rules): producers may extend, consumers must tolerate.

- A consumer MUST NOT reject a bundle because an object carries **unknown fields** — unknown keys in
  `manifest.json`, `schema.json`, snapshot entries, or qualify records are preserved when re-writing
  and ignored otherwise.
- A consumer MUST NOT reject a bundle because a snapshot entry's `slot` is not in its own preferred
  slot set, as long as the slot is declared in the bundle's `schema.json`.
- A consumer MUST accept any bundle with the same **major** `ocf_version`; minor additions are
  always additive and optional.
- Consumers MAY reject structural violations and failures of the semantic invariants, such as a
  snapshot that exceeds its declared budget, conflicting current entries, or invalid lifecycle
  receipts.

## Cross-agent session handoff

OCF's reason to exist is *resume rather than re-retrieve* — and the sharpest case is **resuming on a
different runtime**. A user working a task in one agent (say Codex in an IDE) should be able to switch
to another (say Claude Code), state the task, and continue from exactly where the first agent stopped,
with the committed working state intact. The OCF bundle is precisely that portable session:
`snapshot.json` is the committed working state to restore, and `qualify.jsonl` is the decision trail
that explains it.

### Addressing (multi-dimensional)

A single "current task per user" key is not enough: real deployments run **many users, each with many
concurrent agents, each on multiple tasks**. A resumable bundle is therefore addressed by the tuple

```
(user_id, session_id, task_id)   # who · which work session · which task
```

carried in `manifest.session`. `agent_id` is deliberately **not** part of the address — it identifies
the runtime that *produced* the bundle and changes on handoff (recorded in `session.handed_off_from`).
That is what makes the handoff cross-agent: the resuming runtime matches on `(user, session, task)`,
not on which agent wrote it. The tuple keeps concurrent users/agents/tasks from colliding; the unit
layer (`unit_source` + `unit_refs`, e.g. a Qdrant / sqlite-vec store) handles concurrent reads and
writes through its own tenancy.

### Resume protocol

1. **Checkpoint (producer).** The active runtime keeps the bundle for `(user, session, task)` current —
   appending governance decisions to `qualify.jsonl` and updating `snapshot.json` as entries are
   committed or evicted. It SHOULD checkpoint before yielding (on pause, token exhaustion, or a
   compaction boundary), setting `session.handed_off_from = agent_id`.
2. **Address (consumer).** A different runtime resolves the bundle by `(user_id, session_id, task_id)`.
3. **Restore.** It loads `snapshot.json` and restores the entries **without re-qualifying** (they are
   already committed — see *Compatibility & resume*), after checking `schema.json` compatibility. It MAY
   read the tail of `qualify.jsonl` to understand the most recent admit/reject decisions, and MAY
   hydrate `pointer` / `unit_ref` entries from the referenced unit layer.
4. **Continue.** The runtime proceeds from the restored state — no replay of the original transcript, no
   re-retrieval of the whole corpus.

A runtime that cannot satisfy `schema.json` (incompatible slots / budget) MAY refuse the resume rather
than silently degrade.

### Optional progress metadata

A producer MAY carry governor state across handoff in `manifest.session.progress`. The object and
its fields are optional v0.2 extensions:

- `compaction_epoch` is a non-negative integer starting at zero and advancing once per completed
  compaction within the addressed session and task.
- `no_progress_epochs` is the count of consecutive completed epochs without progress, as judged by
  the producer. It resets to zero when progress is observed.

A receiving governor MAY use those counts when resuming livelock detection. Consumers without
extension support ignore the metadata and preserve it when rewriting the bundle.

### Reference implementation

[Artesian](https://github.com/aquifer-labs/artesian) implements this handoff: it writes OCF bundles
keyed by `(user, session, task)` and exposes `artesian handoff <session>` / a `memory.session.resume`
MCP tool that restores the committed snapshot for a new agent. A session-start hook can auto-resume the
bundle so a user only has to name the task. OCF is the portable contract; an implementation remains
free to store the unit layer however it likes.

## Human control over backend-stored memory

OCF deliberately separates the **bulk memory units** (facts / documents / embeddings, which may live
in a vector database referenced by `unit_source` + `unit_refs`, e.g. `"qdrant"` or `"sqlite-vec"`)
from the **control layer** (`schema.json` + `snapshot.json`). The control layer is small and
human-readable, so an operator can audit and edit — by hand — exactly what the agent holds in force
and how it is governed, even when the underlying memory is a database. A runtime SHOULD treat an
operator's edits to `schema.json` / `snapshot.json` as authoritative on the next import.

## Prior art & relationships

- **ACC / CCS** — Bousetouane, *AI Agents Need Memory Control Over More Context*
  ([arXiv:2601.11653](https://arxiv.org/abs/2601.11653)). The algorithm OCF serializes; OCF is its
  portable on-disk form.
- **Always-on agent state, six axes** — the persistent-state survey
  ([arXiv:2606.30306](https://arxiv.org/abs/2606.30306)) evaluates any unit of agent state along
  *Authority, Scope, Mutability, Provenance, Recoverability, Actionability*. OCF covers them as:
  Authority — `author_id` + the optimistic-lock rule; Scope — `namespace` + `access_list`;
  Mutability — `version` + logged `merge`/`supersede`; Provenance — `unit_ref` + `qualify.jsonl`;
  Recoverability — soft-archive before delete + bundle-level resume; Actionability — the bounded
  snapshot itself (state an agent acts *from*, not an archive it searches).
- **Working-memory models** — *ClawVM* (harness-managed virtual memory, typed pages) and *AMV-L*
  (value-driven lifecycle tiers) formalize the bounded working set, but ship no portable format.
- **Portable Agent Memory** ([arXiv:2605.11032](https://arxiv.org/abs/2605.11032)) — a five-component
  portable memory with cryptographic provenance; its *working* component is a flat list and it lists
  temporal validity as future work, so it does not cover OCF's bounded snapshot + qualify log.
- **Unit-layer formats** OCF composes with via `unit_source` / `unit_refs`:
  [Portable AI Memory](https://portable-ai-memory.org),
  [AMP](https://github.com/agentmemoryprotocol/agentmemoryprotocol),
  [OAMP](https://github.com/deep-thinking-lab/open-agent-memory-protocol),
  [MemoryGrain / OMS](https://memorygrain.org), and plain files.
- **[W3C AI-Agent-Memory-Interop](https://www.w3.org/community/ai-agent-memory-interop/)** — the
  encryption / identity envelope; an OCF bundle is a payload inside it.
- **Adjacent stack layers** —
  **OKF v0.3** (`open-knowledge-format @ 527e81aff55992be21507e97004286789126f88c`,
  `spec_sha256 = a1fcc51be23fce5c1e4e198f0a71af6046a5286503959caa4009311f74fac3f1`; historical
  catalog reference: [GoogleCloudPlatform/knowledge-catalog/tree/main/okf](https://github.com/GoogleCloudPlatform/knowledge-catalog/tree/main/okf))
  (*what an organization knows*; bundles may declare alignment via optional `manifest.okf_version`),
  [MCP](https://modelcontextprotocol.io) (*what an agent can do*),
  [ARD](https://github.com/ards-project/ard-spec) (*where to find tools*).
