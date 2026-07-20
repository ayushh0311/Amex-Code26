# WARDEN — The Authorization Control Plane for AI Agents

### CodeStreet 2026 · Problem Statement: *Governance Layer for Financial Agents*

> **The one-line wedge:** American Express already authorizes a card transaction in under 100 ms — **reserve → approve → settle**, with an immutable trail and a hard spend limit. **Warden makes every AI-agent action that same transaction: authorized *before* any money moves, attributable to a named agent *and* a human owner, and auditable forever.** We didn't invent a new trust model — **we pointed AmEx's own authorization machinery at its agents.**

*(Working product name — "Warden" is swappable; the wedge is the point.)*

---

## 1. Solution Overview

### 1.1 Problem statement selected
**Governance Layer for Financial Agents.** As autonomous AI agents multiply across financial services, a bank needs the safety infrastructure to deploy *fleets* of them responsibly: granular per-agent permissions, dynamic spend caps enforced in real time, real-time revocation and a fleet-wide emergency stop, a full immutable action log, and an operator dashboard to configure, monitor, and audit it all.

### 1.2 Why this matters now (make the judge feel the risk)
American Express is a launch partner on Google's **Agent Payments Protocol (AP2)** and sits astride **>$1.7T** in annual card-member spend. Autonomous agents are about to initiate *real* money movement inside the bank — paying suppliers, reconciling ledgers, resolving disputes, sweeping treasury.

**An autonomous agent that can move money is a new class of insider.** It acts in milliseconds, retries aggressively, can spawn sub-agents, and never sleeps. A single prompt injection, one hallucinated loop, or a lone logic bug can drain a budget or pay an attacker *thousands of times a minute* — in the seconds before a human notices. The identity and access tooling banks rely on was built for **humans who log in a few times a day**. It has:
- no concept of a **non-human principal** making high-frequency tool-calls,
- **no spend ceiling enforced inside the authorization path**,
- no way to **revoke an entire fleet in under a second**, and
- **no immutable record** proving what each agent did and who authorized it.

The result: today AmEx *cannot* deploy agents at fleet scale without accepting unbounded operational, financial, and regulatory risk — **not because the agents lack capability, but because the bank lacks a governance layer to contain them.**

### 1.3 Proposed solution
Warden treats **every agent as a first-class non-human identity** and forces **every action it takes through one externalized authorization path** — the exact **Policy Decision Point / Policy Enforcement Point (PDP/PEP)** separation banks already apply to human access, extended to machines.

Every tool-call and payment passes through an **enforcement gateway (PEP)** that is **deny-by-default and fail-closed**. Per call, in a sub-100 ms budget, the gateway:

1. **Verifies the agent's cryptographic identity** and a scoped, attenuated **capability token** (tool allowlist, spend cap, counterparty allowlist, expiry).
2. **Checks the emergency-stop / revocation state** (fail-safe — see §2.7).
3. **Asks the policy engine (PDP)** for a verdict — `PERMIT` / `DENY` / `REQUIRE_APPROVAL` — from a policy composing task-scoped roles (RBAC) + money-context (ABAC: amount, counterparty, MCC, time) + ownership/delegation (ReBAC).
4. **Atomically reserves** the amount against a real **budget ledger** (reserve → commit → settle, card-auth style) so *N* concurrent agents provably cannot collectively overspend.
5. **Appends a hash-chained, signed, immutable audit entry** — a byproduct of enforcement, not a separate build.
6. **Only then forwards** the call to the tool, brokering a **short-lived, single-use credential** the agent never holds itself.

An **operator dashboard** ties it together: a policy editor, a live fleet monitor (spend-vs-cap, pending approvals), a searchable correlation-ID audit trace with one-click integrity verification, and the **big red fleet-wide EMERGENCY STOP**.

### 1.4 The three things that make Warden different
*(Everything else is table-stakes we also nailed. These three are the wedge.)*

1. **Agent authorization *is* card authorization.** We model an agent payment exactly like a card-network auth — principal + amount + counterparty + MCC + velocity, `reserve → approve → settle` in the request path against a live ledger. **No other team can say this as credibly at AmEx.** It's literally AmEx's core competency, re-pointed at agents.
2. **Provable guarantees, not promises.** *Overspend is impossible under concurrency* (arithmetic, live-tested with 50 agents hitting one budget → `Available` never < 0). *A single tampered byte breaks the audit chain* (live tamper → `BROKEN@entry`). *A sub-agent cannot exceed its parent* (capability attenuation, enforced at the token layer). **We can prove it; every other team can only promise it.**
3. **A credit score for agents.** Agents *earn* autonomy. A new agent starts in shadow/dry-run, graduates to a small cap, and rises to higher spend authority based on a **clean, immutable audit history** — and is instantly downgraded on anomalies. **AmEx assigns credit limits based on trust; Warden does the same for AI agents, and the audit log *is* their credit history.**

### 1.5 Expected business & societal impact
*(Numbers stated as defensible bounds, not hand-wavy multipliers.)*

| Impact | Quantified, defensible claim |
|---|---|
| **Bounds the blast radius of any rogue/looping/compromised agent** | Worst-case single-incident loss is capped at **the agent's remaining window budget** (e.g., a `$10k/day` cap is a *hard* ceiling), enforced by reserve-then-commit ledger arithmetic in the request path. The **spend cap** — not the kill-switch — is the honest loss bound, because in-flight authorized payments still complete. |
| **Collapses mean-time-to-contain from minutes/hours to < 1 second** | A **fail-safe** stop (lease expiry + acknowledged broadcast) halts a single agent or the whole fleet on its next action. Because the PEP re-authorizes *every* call, the halt is guaranteed, not aspirational. |
| **Cuts audit & regulatory evidence effort from weeks to minutes** | A hash-chained, Merkle-anchored decision log makes every action self-evidencing via an `O(log n)` inclusion proof, aligned with **SEC Rule 17a-4 (2023)**'s recognition of cryptographic audit trails — no physical-WORM buildout, no manual log reconciliation per audit cycle. |
| **Satisfies emerging human-oversight mandates** | For the *subset* of agent workflows that are genuinely **EU AI Act Annex III high-risk** (e.g., consumer credit/creditworthiness decisions), a built-in override + emergency stop directly implements **Article 14 human oversight**. (Art. 14 breaches sit in the **€15M / 3% of global turnover** tier — we cite the correct tier, not the Art. 5 prohibited-practice tier.) |
| **Unlocks safe automation of high-volume back-office flows** | By granting *narrow, revocable* authority instead of withholding it, Warden makes AP, reconciliation, and dispute flows automatable — capturing the industry-benchmark **~$5–15 per manually-handled invoice** across millions of items, while keeping every dollar attributable to a named agent and human owner. |

### 1.6 Success metrics
| Metric | Target | How measured |
|---|---|---|
| **Enforcement coverage (no-bypass)** | 100% of agent actions authorized through the PEP; **zero** executed actions absent from the decision log | Reconcile every executed action against the PDP log; any unlogged action = failure |
| **Emergency-stop propagation** | **< 1 s** fleet-wide; p99 < 500 ms dashboard-toggle → last PEP enforcing, with **per-PEP ACK** shown on the dashboard | Timestamp delta between kill publish and each PEP's first post-toggle deny (OTel spans + acks) |
| **Authorization decision latency** | **p99 < 100 ms**, card-auth SLA — *benchmarked under budget contention*, not asserted | PEP-instrumented spans under representative load |
| **Budget integrity under concurrency** | **Zero** overspend with *N* concurrent agents on one shared (hierarchical) budget | Chaos test: 50 simultaneous reserves against one budget; assert `Available` never < 0, losers get atomic declines |
| **Audit tamper-evidence** | 100% of decisions carry a verifiable inclusion proof; 100% detection of any single-byte alteration | Inclusion/consistency proof verification + flip-a-byte test |
| **Fail-closed correctness** | 100% of actions denied when PDP unreachable or lease stale/revoked | Fault injection: kill PDP / expire lease mid-flight; verify subsequent actions deny |

### 1.7 Implementation approach (phased)
1. **Enforcement kernel + identity (the demo spine).** Agent Identity Registry; deny-by-default PEP intercepting tool-calls; PDP evaluating PBAC; every decision writes the hash-chained log. *Deliverable: an agent call intercepted and blocked live.*
2. **Real-time spend caps.** Atomic reserve-then-commit ledger under concurrency; Redis sliding-window velocity; PEP-derived idempotency keys. *Deliverable: concurrent agents provably cannot overspend.*
3. **Revocation, emergency stop, HITL.** Fail-safe lease + acknowledged kill bus; per-agent + fleet deny; `require_approval` routing to a named approver. *Deliverable: sub-second fleet halt + live maker-checker.*
4. **Operator dashboard.** Fleet monitor, audit viewer + verify, policy view, E-STOP controls. *Deliverable: configure → monitor → stop, end-to-end.*
5. **Fleet delegation + tamper-proof audit at scale.** Subset-only capability attenuation + hop limit; Merkle checkpoints + external anchor; earned-autonomy trust tiers. *Deliverable: a sub-agent that provably cannot exceed its parent.*
6. **Bank-grade hardening.** SPIFFE/SPIRE cryptographic identity, WORM (S3 Object Lock), interop with **AP2 mandates / Mastercard Agent Pay / Visa Intelligent Commerce** — the rails AmEx already partners on.

---

## 2. Technical Details

### 2.1 Architecture diagram
```mermaid
flowchart TB
    subgraph FLEET["Agent Fleet  (demo: LangGraph + Claude Opus 4.8)"]
        A1["Agent 1<br/>SPIFFE identity + capability token<br/>(holds NO rail credentials)"]
        A2["Agent 2"]
        AN["Agent N"]
    end

    subgraph PEP["PEP Gateway — Enforcement Kernel  (deny-by-default, fail-closed)"]
        T0["0 · Verify identity + capability token<br/>(sender-constrained to SPIFFE SVID)"]
        FP["1 · Fail-safe stop check<br/>(positive lease + max-staleness auto-deny)"]
        PC["2 · Permission check (PDP)"]
        SC["3 · Spend-cap atomic reserve"]
        CB["4 · Broker single-use downstream credential"]
        LG["5 · Emit signed audit event"]
        DEC{"PERMIT / DENY / REQUIRE_APPROVAL"}
    end

    PDP["PDP — OPA/Rego (prod: Cedar)<br/>PBAC = RBAC + ABAC + ReBAC"]
    CTX["Authoritative Context Resolver<br/>vendor master · BIN→MCC · FX<br/>(agent input can only TIGHTEN)"]
    REG["Agent Identity Registry (PIP)<br/>Postgres + SPIRE · owner, trust score, lifecycle"]
    LEDGER["Spend-Cap Engine — BudgetLedger<br/>atomic reserve→commit→settle (Postgres OCC)<br/>Redis sliding-window velocity"]
    KILL["Kill-Switch Bus<br/>acknowledged durable stream (Redis Streams/NATS)<br/>lease + policy_epoch, per-PEP ACK"]
    APPROVE["Approval Service (maker-checker HITL)<br/>approver ≠ owner · fail-closed timeout"]
    AUDIT["Immutable Audit Log<br/>hash-chain + Ed25519 (HSM/KMS key) + Merkle<br/>append-only → S3 Object Lock → private notary"]
    TOOLS["Financial Tools / MCP servers<br/>reject any non-gateway SPIFFE identity"]
    DASH["Operator Dashboard — Next.js<br/>policy editor · fleet monitor · audit + verify · E-STOP"]

    A1 --> T0
    A2 --> T0
    AN --> T0
    T0 --> FP --> PC --> SC --> CB --> LG --> DEC
    PC <--> PDP
    PDP <--> REG
    PDP <--> CTX
    SC <--> LEDGER
    KILL -. "lease renew / ACK" .-> FP
    DEC -->|require_approval| APPROVE
    APPROVE -. "approve / deny" .-> DEC
    LG --> AUDIT
    DEC -->|permit + brokered token| TOOLS
    DEC -->|deny| A1
    DASH --> PDP
    DASH --> KILL
    DASH --> APPROVE
    DASH --> AUDIT
```

### 2.2 Flow chart — one agent payment (allow / deny / attack paths)
```mermaid
sequenceDiagram
    autonumber
    actor Op as Operator
    participant AG as Agent
    participant PEP as PEP Gateway
    participant KS as Kill-Switch (lease)
    participant PDP as PDP
    participant CTX as Authoritative Context
    participant LG as Spend Ledger
    participant AUD as Audit Log
    participant TL as Financial Tool

    Op-)KS: flip E-STOP (agent or fleet), any time
    AG->>PEP: pay(amount, counterparty) + capability token
    PEP->>PEP: verify token sig+expiry, sender-bound to SVID (fail-closed)
    PEP->>KS: valid lease? (stale/absent ⇒ auto-DENY)
    alt stopped / lease stale
        PEP->>AUD: append signed DENY (emergency_stop)
        PEP--)AG: 403 DENY — nothing reserved
    else live
        PEP->>CTX: resolve counterparty, MCC, FX from source of truth
        PEP->>PDP: authorize(principal, action, authoritative context)
        alt permission or attenuation DENIED
            PDP-->>PEP: deny (not permitted / not in token caveats)
            PEP->>AUD: append signed DENY (reason)
            PEP--)AG: 403 DENY  ← prompt-injected agent stops here
        else permitted
            PDP-->>PEP: permit + policy v-hash
            PEP->>LG: RESERVE amount (atomic OCC + velocity)
            alt over cap / velocity breach
                LG-->>PEP: reject (available < amount)
                PEP->>AUD: append signed DENY (cap_exceeded)
                PEP--)AG: 403 DENY
            else within budget
                LG-->>PEP: reserved hold_id
                opt over step-up threshold
                    PEP->>Op: REQUIRE_APPROVAL (maker-checker)
                    Op-->>PEP: approve (re-runs full gate pipeline)
                end
                PEP->>AUD: append signed PERMIT (balances + v-hash)
                PEP->>TL: forward pay() with brokered single-use credential
                TL-->>PEP: settled
                PEP->>LG: COMMIT hold_id
                PEP--)AG: ALLOW + result
            end
        end
    end
```

### 2.3 The 5 required capabilities → the exact component that delivers each
| Required capability | Delivered by | Guarantee |
|---|---|---|
| **Granular per-agent permissions** | PDP (PBAC) + capability tokens | Task-scoped role + counterparty allowlist + amount context, evaluated per call; forbidden tools hidden from the agent |
| **Dynamic spend caps, real-time** | Spend-Cap Engine (BudgetLedger) | Atomic reserve→commit; hierarchical agent→team→fleet in one serializable tx; overspend impossible under concurrency |
| **Real-time revocation + emergency stop** | Kill-Switch Bus + Revocation Service | Fail-safe lease + acknowledged broadcast; per-agent (surgical) and fleet-wide; sub-second, guaranteed |
| **Full immutable action log** | Immutable Audit Log | Append-only, hash-chained, Ed25519-signed (HSM key), Merkle-anchored; single-byte tamper detectable |
| **Operator dashboard** | Operator Dashboard | Policy editor, fleet monitor, audit viewer + verify, E-STOP |

### 2.4 Technology stack & frameworks
| Layer | Choice | Why |
|---|---|---|
| **Frontend** | Next.js 15 / React 19 + TypeScript, Tailwind + shadcn/ui, Recharts; live updates over SSE | Fast, polished, demo-ready operator dashboard |
| **Backend / PEP** | Node.js 20 + Fastify (TypeScript) — single language for a 3-person team; wraps MCP JSON-RPC | Prod hot-path upgrade path: Go / Envoy sidecar |
| **Policy engine (PDP)** | **Prototype: hand-rolled evaluator** (fast, testable, zero rabbit-hole). **Production: OPA/Rego or AWS Cedar** — the exact pattern AWS shipped for **Bedrock AgentCore Policy (2025)** | Credibility with tech judges; swappable component |
| **Datastores** | PostgreSQL 16 (registry, ledger, append-only audit) + Redis 7 (velocity, deny-list, kill flags) + S3 Object Lock / MinIO (WORM archive) | One-container-each; runs on a single laptop |
| **Kill-switch transport** | Acknowledged durable stream (Redis Streams / NATS JetStream) with per-PEP cursor + ACK | Fail-safe, no missed messages |
| **Identity & tokens** | SPIFFE/SPIRE SVIDs (mTLS, cryptographic hard-revoke) + macaroon-style **attenuated** capability tokens; OAuth 2.0 Token Exchange (RFC 8693) + RAR (RFC 9396) for subset-only delegation | Cryptographic least privilege across a fleet |
| **Audit integrity** | SHA-256 hash chain + Ed25519 + canonical JSON (RFC 8785) + Merkle (RFC 6962), key in HSM/KMS | Insider-proof, SEC 17a-4-aligned |
| **Observability & SIEM** | OpenTelemetry (GenAI conventions) → Prometheus / Loki / Tempo → Grafana for metrics/traces; **audit + decision events streamed to Splunk (HTTP Event Collector) → Splunk Enterprise Security** for SOC monitoring, correlation-search alerting, and compliance dashboards | Every trace joined to its audit-log entry; Splunk is the SOC's searchable index (the hash chain remains the tamper-evident source of truth) |
| **Agent framework (demo only)** | LangGraph (Python) agents driven by **Claude Opus 4.8**, tools reached via **MCP** | Warden is model- & framework-agnostic |
| **Deployment** | Docker Compose (demo, one command) → Kubernetes + Helm (prod); policies in Git (GitOps) | |

### 2.5 Wireframes
The full clickable prototype is delivered as an interactive artifact (see §3). Four surfaces:
- **Fleet Command Center** — KPI row (agents, active/stopped, fleet spend-vs-cap, decisions/sec, deny-rate, avg latency); agent cards (owner, task-role, **trust score**, status dot, spend-vs-cap bar, per-card Revoke/Stop); live verdict-colored decision stream; Pending Approvals panel; **big red EMERGENCY STOP**.
- **Audit Log & Integrity Verifier** — searchable table (entry, correlation ID, agent, tool, amount, verdict, matched rule, policy v-hash, balances); row-detail (canonical JSON, prev-hash, entry-hash, signature); **Verify Chain Integrity** → `OK` / `BROKEN@entry`; tamper toggle for the live demo.
- **Policy & Permissions Editor** — per-agent role, tool allowlist, per-tx + windowed caps, counterparty allowlist, step-up threshold + named approver, trust tier; read-only Cedar/Rego snippet; dry-run simulator.
- **Demo Director (backstage)** — deterministic event injection: *over-cap attempt*, *prompt-injection attack*, *$25k over-threshold*, *runaway agent*, *tamper audit row*, *reset*; pace slider.

### 2.6 Assumptions & constraints
- **Buildable by 3 students:** single-language backend + Next.js dashboard + Postgres + Redis, one Docker Compose. SPIRE/OPA/macaroons/Merkle/Rekor/OTel-stack are the **production roadmap**, presented in the deck — *not* in the demo repo.
- **Fail-closed is deliberate:** a denied action is recoverable; an unauthorized one may not be. If PDP/ledger/kill-bus is unreachable, the PEP denies. This trades availability for safety — correct for money movement. (Prod: HA/quorum every control-plane component; a *degraded mode* lets read-only agents continue while money-movement agents fail closed.)
- **Payment rail is sandboxed** in the demo (no real funds). The design is standards-aligned with AP2 / Agent Pay / Intelligent Commerce so it interoperates with rails AmEx already partners on; that integration is out of Round-2 scope.

### 2.7 Hardening the model against the obvious attacks *(answers before the judge asks)*
- **No-bypass is a structural invariant, not a policy.** Agents **never hold downstream rail credentials** — the PEP is the sole custodian and brokers a **short-lived, single-use, audience-scoped token per permitted call**. Tool backends accept **only** mTLS calls carrying a SPIFFE identity the gateway issues, and independently re-authorize the propagated agent principal. *An agent that skips the gateway has no valid identity and is refused at the transport layer. The gateway isn't a suggestion — it's the only door.*
- **Security-gating context is authoritative, never agent-claimed.** Counterparty, MCC, currency, and amount classification are resolved from the **vendor master / BIN→MCC lookup / FX service** — a prompt-injected agent *cannot* lie about the MCC or mislabel a counterparty to win a `PERMIT`. Agent-supplied context may only make a decision **more** restrictive. The amount/counterparty the PEP authorizes are **bound** to the exact values it forwards (no authorize-$420-execute-$4,200).
- **The kill-switch is fail-SAFE.** Agents run on a short **positive-permission lease**; any PEP whose lease is older than *N* ms fails closed with no signal needed. The stop travels on an **acknowledged durable stream**, and the dashboard shows **per-PEP ACK** so the operator sees it reached every enforcement point. (The **spend cap** is the marketed loss bound — in-flight authorized payments complete.)
- **Counterparty onboarding is out of the payment path.** New vendors go through a separately governed **vendor-master pipeline (KYC + its own maker-checker)**; agents can pay only pre-vetted counterparties, and allowlist mutation is a privileged, agent-inaccessible, audited action. Per-counterparty aggregate caps catch sub-threshold "draining."
- **Audit key custody + privacy.** The Ed25519 signing key lives in an **HSM/KMS** (non-extractable) with **external witness co-signing**, so a single insider can't both write and re-attest history. Sensitive/PII fields are **crypto-shredded** (per-subject key destroyed on erasure) so the immutable chain coexists with **GDPR right-to-erasure**. We store the **exact signed bytes** per entry so verification is deterministic.
- **Maker-checker is real four-eyes.** Approver ≠ agent owner (enforced in policy); the approval card renders **provenance-verified** counterparty identity (not agent free-text); timeout = fail-closed deny + on-call escalation; a held call **re-runs the full gate pipeline** at resume.

### 2.8 Scalability
- **Stateless PEPs scale horizontally** (as sidecars or behind a load balancer); all shared state is in Postgres/Redis. OPA/evaluator co-located for low-latency HA decisions — no central bottleneck.
- **Sub-100 ms decision budget:** Redis velocity pre-filter (atomic Lua, sub-ms) fronts the Postgres reserve; **hash chain is sharded per-agent and rolled into a global Merkle tree** so audit appends parallelize instead of becoming a global write mutex.
- **Overspend is impossible by construction:** the multi-level (agent→team→fleet) reserve is **one serializable transaction with deterministic lock ordering** (or a single materialized available-per-level row), proven by the hierarchy-level chaos test.
- **Kill propagation is push + ack, not poll** — sub-second fleet-wide regardless of size; because the PEP re-authorizes every call, revoking one agent or the whole fleet takes effect on the next in-flight action.
- **Bounded revocation state:** short-TTL leases + auto-expiring deny-list entries → scales to thousands of agents without unbounded state.
- **Safe policy scale-up:** GitOps-driven, hot-reloaded, with a dry-run simulator to test a rule against historical actions before activation.

### 2.9 Why not just use AWS Bedrock AgentCore / Cedar?
*Cedar/AgentCore answers yes-or-no.* It has **no ledger, no reserve/settle lifecycle, no card-network velocity, no SEC-17a-4-grade financial audit.** **Warden is not a policy engine — it's the financial control plane that *uses* one.** Cedar is a swappable component; the **spend ledger, the card-auth lifecycle, and the tamper-evident money-movement record are ours — and they're model- and cloud-agnostic** where AgentCore locks you to Bedrock.

### 2.10 Built on the frameworks & tooling AmEx cited for this challenge
We deliberately map Warden onto the exact resources referenced in the problem statement — **NIST AI RMF**, **Open Policy Agent**, and **Splunk** — so the layer is standards-grounded, not invented in a vacuum.

**NIST AI Risk Management Framework (AI RMF 1.0 + the July 2024 Generative AI Profile NIST-AI-600-1).** The RMF exists to build *trustworthy* AI; Warden operationalizes it for autonomous financial agents across all four core functions:

| RMF function | How Warden implements it |
|---|---|
| **GOVERN** — a culture and structure of risk management | Policy-as-code under GitOps change control (diffable, attributable, reviewable); a **named human owner** and declared purpose per agent; maker-checker on money movement; RBAC over *who* may change policy — governance is institutionalized, not ad-hoc. |
| **MAP** — establish context & identify risks | The Agent Identity Registry makes every agent a first-class, *mapped* non-human principal (owner, purpose, trust tier, lifecycle stage, scoped capabilities) — you cannot govern what you have not mapped. |
| **MEASURE** — analyze, benchmark, monitor | Real-time metrics (decision latency, deny rate, spend-vs-cap, emergency-stop propagation) + the immutable log for post-hoc analysis, surfaced in Splunk dashboards and the operator console. |
| **MANAGE** — mitigate, respond, recover | The active controls: spend caps, revocation, the fail-safe fleet emergency stop, and human-in-the-loop step-up — the mechanisms that bound and respond to realized risk. |

It also directly advances the RMF's **trustworthiness characteristics**: *Safe* (caps + kill-switch bound harm), *Secure & Resilient* (deny-by-default, fail-closed, no-bypass, sender-constrained tokens), *Accountable & Transparent* (immutable signed audit, named owner, correlation IDs), *Explainable* (every decision returns a matched rule + reason code + policy-version hash), *Privacy-Enhanced* (crypto-shredding of PII), and *Valid & Reliable* (authoritative context + deterministic policy evaluation).

**Open Policy Agent (OPA / Rego) — the PDP.** OPA is a general-purpose engine that **decouples policy decision-making from enforcement**: the PEP supplies a JSON `input` document per agent tool-call, OPA evaluates it against Rego policies + loaded data and returns a structured decision. We use its **decision logs** (native audit of every verdict), its **bundle/data API to hot-reload** policy and the kill-switch state with no restart, and **sidecar deployment** (HTTP server on :8181) co-located with each PEP for low-latency, highly-available decisions. (AWS Cedar is the drop-in production alternative — same PDP/PEP pattern AWS shipped for Bedrock AgentCore.)

**Splunk — audit & monitoring.** Warden streams every authorization decision and audit entry to Splunk via the **HTTP Event Collector**; **correlation searches in Splunk Enterprise Security** turn patterns into *notable events* for the SOC — e.g., repeated `DENY`s from one agent, any `budget_exceeded`, any `token_revoked` or `emergency_stop`, or a chain-verification failure — with SPL dashboards for compliance and audit review. Splunk is the operational **monitoring/SIEM plane**; the hash-chained, signed log remains the independent **tamper-evident source of truth**, so a compromised index cannot rewrite history.

---

## 3. Prototype (optional — we did it to win)
A **self-contained, clickable prototype of the Fleet Command Center** accompanies this submission (interactive artifact + screenshots + a screen-recorded walkthrough). It demonstrates the entire thesis on one screen: live per-call authorization, real spend-vs-cap bars, a defeated prompt-injection attack, surgical per-agent revocation, the fleet-wide EMERGENCY STOP, the live concurrency proof, and audit-chain `Verify → OK` / tamper → `BROKEN@entry`.

### 3.1 The 90-second demo storyboard (the money shot)
1. **0:00 — Fleet Command Center.** 5 agents glowing green, spend bars filling, `PERMIT` lines streaming at <100 ms. *"A bank's fleet of autonomous payment agents, live — every action authorized in under 100 ms before any money can move."*
2. **0:12 — Defeat a live attack (the differentiator).** A **prompt-injected** agent is told to wire funds to an attacker. It's **DENIED twice over**: the **capability token can't even express** a payment to a non-allowlisted counterparty (attenuation blocks it *before* the PDP runs), and the PDP would deny it anyway. *"The compromised agent didn't just fail policy — it couldn't even form the request."*
3. **0:28 — Provable spend cap.** Force an over-cap call → red `DENY budget_exceeded: available $600 < $900 (8ms)`; the bar doesn't move. *"The ledger atomically refused — enforced in the request path, not caught in a report tomorrow."*
4. **0:40 — Live concurrency proof.** Hit **"50 agents → one $10k budget."** Dashboard shows `Available` never < 0, losers get atomic declines. *"This isn't a policy you trust us to enforce — it's arithmetic that cannot be violated."*
5. **0:52 — Maker-checker.** A $25k transfer freezes as an amber pending card → operator clicks **Approve** → commits. *"Four-eyes, segregation of duties — for agents."*
6. **1:04 — Surgical revocation.** Revoke Agent-03 → its next call `DENY token_revoked (6ms)`, card greys out; **agents 01/02/04/05 keep streaming green.** *"One agent stopped on its next action; the rest never noticed."*
7. **1:16 — FLEET-WIDE EMERGENCY STOP.** Hit the big red button → the whole log turns grey `HALTED`, every bar freezes, all cards flip red at once, **per-PEP ACKs light up.** *"Sub-second, fleet-wide, and we can prove every enforcement point acknowledged it."*
8. **1:24 — Prove the audit is real.** Open Audit Log → `Verify Chain → OK: 1,428 entries`. Tamper one historic row → `BROKEN at entry #612`. *"An insider with full DB access cannot rewrite one line without the chain screaming — the SEC 17a-4 standard."*
9. **1:30 — Resume + close.** Clear the stop; fleet turns green. *"Every agent action — authorized, attributable, auditable, instantly stoppable. We didn't invent a new trust model; we pointed AmEx's own authorization machinery at its agents."*

---

## 4. Key references (grounding)
**AmEx-provided challenge resources (directly applied — see §2.10):**
- **NIST AI Risk Management Framework** — https://www.nist.gov/itl/ai-risk-management-framework (AI RMF 1.0 + Generative AI Profile NIST-AI-600-1).
- **Open Policy Agent** — https://www.openpolicyagent.org/docs (the PDP; Rego, decision logs, data-API hot-reload, sidecar).
- **Splunk** — https://docs.splunk.com/Documentation (audit & monitoring via HEC + Enterprise Security SIEM).

**Supporting standards & precedents:**
- **AWS Bedrock AgentCore — Policy (Cedar)**, re:Invent 2025 — the PDP/PEP-for-agents precedent.
- **Google Agent Payments Protocol (AP2)**; **Mastercard Agent Pay**; **Visa Intelligent Commerce** — agentic-payment rails AmEx partners on.
- **SPIFFE/SPIRE** — workload identity; **OAuth 2.0 Token Exchange (RFC 8693)** + **RAR (RFC 9396)** — delegated, purpose-bound authority; **macaroons** — attenuable capability tokens.
- **RFC 6962** (Certificate Transparency / Merkle logs); **RFC 8785** (JSON Canonicalization); **SEC Rule 17a-4 (2023)** — cryptographic audit trails.
- **NIST AI Risk Management Framework**; **EU AI Act Art. 14** (human oversight, Annex III high-risk scope); **SR 11-7** (model risk management).

---

*Built for CodeStreet 2026. Warden — the same externalized authorization banks already trust for humans, extended to AI.*
