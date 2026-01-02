# How We Designed Execution: Core, EIP, and “Constitutional Authority”

> **A note on how we dispatch and verify work in a fast-moving marketplace, and why we put authority in one place.**

---

## The Context: More Agents, More Machines, Not More Authorities

The surge of AI Agents and automation runtimes made one thing clear in the market:

* Providers compete on **execution capability**
* Platforms fail when **truth and responsibility are fragmented**
* Conflicting lifecycle or billing claims erode trust quickly

But our challenge was never:

> “Which node should become the authority?”

Our challenge was:

> **“How do we let many executors run work reliably,
> while keeping one authority accountable for lifecycle, verification, and billing?”**

So we made a domain-driven decision:

**Execution is distributed. Authority is not.**

---

## Two Planes, One Rule: Capability vs Authority

We designed the system with two roles that never overlap in responsibility.

### **Platform Core (Core)**

The **single constitutional authority** that:

* Accepts client intent
* Decides routing, retries, and supplier handoff
* Tracks execution evidence
* Verifies task artifacts
* Adjudicates lifecycle state once
* Records billing truth once

Core does not run heavy workloads itself.

Core decides what becomes **accepted truth**, after verifying the evidence.

---

### **EIP Providers (EIP)**

The execution competitors that:

* Only **execute assigned work**
* Never compete for authority
* Never declare final terminal states
* Only report **observed facts**
* Use transport paths (Webhook or Kafka) only to deliver facts, not truth

> **Core adjudicates truth. EIP reports evidence.**

---

## CAS（Compare-And-Swap）

In execution marketplaces:

* Messages get retried
* Executors crash or reconnect
* Events arrive out of order
* Attempts overlap
* Artifacts are uploaded but may not be retrievable immediately

This is normal.

So Core uses **atomic concurrency protection (CAS)** to ensure:

* One state transition succeeds
* Terminal states don’t flip unpredictably
* Out-of-order events never regress state
* Retries converge deterministically

> **We don’t coordinate multiple authorities.
> We protect one authority from concurrency conflicts.**

---

## Facts Are Immutable. State Is Derived.

We learned early that turning incoming reports directly into lifecycle state creates fragile behavior.

So we enforce a stricter principle:

* **Facts are append-only evidence**
* **State is derived by Core after verification**
* **Transport never changes the meaning of a fact**

This gives us:

* A stable audit trail
* Reproducible lifecycle decisions
* Clear dispute evidence
* Coherent billing accountability

---

## The Defects

This design still has natural limitations:

1. **Core authority availability can pause adjudication**
   → So we reduce machine risk without distributing authority.
2. **Reports may be incomplete**
   → We never let missing evidence decide truth.
3. **Delivery is at-least-once**
   → So dedup and ordering must live at Core, not between executors.

---

## The Mitigation Direction We Can Act On Today

Without introducing consensus protocols, we reduce risk by strengthening the authority boundary and observability semantics:

* Reduce Core machine risk with **primary-standby database replication and automated failover**
* Measure supplier trust through **evidence-based reliability scoring**, not claims or elections
* Base lifecycle completion on **artifact verification**, not report volume
* Deduplicate and enforce ordering **at Core**, so user-visible state never regresses

> **The system doesn’t get simpler by magic.
> It gets simpler by responsibility design.**

---

## What This Wiki Represents

This Wiki exists to document:

* **Why Core is the authority**
* **Why EIP only executes**
* **Why facts are immutable evidence**
* **Why state is derived, not claimed**
* **Why transports don’t change meaning**
* **Why we protect authority from concurrency, not from competition**

To record the **system semantics that keep the marketplace reliable today**.

---

## Expectation

We focus on the marketplace first because that’s where:

* Execution must scale
* Truth must not drift
* Billing must be auditable
* Disputes must be replayable
* Suppliers must onboard easily
* Clients must see one coherent outcome

And the only expectation we keep for later is simple and honest:

> **We hope the same responsibility model that coordinates software execution
> can someday be quiet and practical enough to coordinate machines and robots too —
> not as a big leap, but as a natural next stage of expression.**

Not today.

Just closer, later, when it makes sense.
