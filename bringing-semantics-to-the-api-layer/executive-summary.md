# Bringing semantics to the API layer

**Executive Summary — September 2026**

How JSON-RPC-LD and CPCP carry meaning, validation and accountability to the seam
where AI agents act on systems of record.

> **BOTTOM LINE**
>
> Semantic layers define what enterprise data means, but that meaning is lost when an
> agent calls an API. JSON-RPC-LD puts meaning into every message, and CPCP turns
> agent reads and writes into versioned, checkable contracts. Both are early-stage and
> worth a focused pilot.

## 01 — The problem

Most AI-readiness frameworks put meaning inside the data platform. A semantic layer sits between
domains and data products, and agents reach those products over MCP. Integration frameworks
standardize the other half: how an AI app discovers tools, and how services exchange REST/JSON.

Neither picture addresses what a message means when it crosses the API boundary. Structure
travels on the wire, but meaning, validity and intent do not. That gap matters most once agents
stop reading data and start writing to production systems.

## 02 — The approach

Two related open specifications close this gap in layers, shown in Figure 1.

JSON-RPC-LD is the base protocol. It extends JSON-RPC 2.0, the same envelope MCP uses, in two
ways. Every request and response must include a JSON-LD `@context` that maps each field to a
globally unique identifier. SHACL is the required validation mechanism, and each server or profile
publishes its own shapes. No unconstrained data types are allowed, so a field like `userId` stops
being a team convention and becomes a defined, checkable term.

CPCP (Coordination-Protocol-Contract-Package) builds on it. It defines the terms on which a
deterministic system lets a non-deterministic agent in. PULL is read access to grounded Context.
PUSH is write access through a typed, closed-shape Effect that carries an `operationId`, so a
retry repeats the same write instead of creating a duplicate. Each grant ships as a versioned Git
repo, so contracts can be pinned, deployed and audited instead of drifting.

![Figure 1. The semantic API stack.](figures/figure-1-semantic-api-stack-full.png)

**Figure 1.** The semantic API stack. CPCP defines the grant (PULL reads, PUSH writes, packaged
contracts) on top of JSON-RPC-LD, which defines the shapes. Both sit behind existing
authentication and authorization.

## 03 — Business value

At the seam, CPCP answers four questions. Does the payload mean what the contract says? Is the
requested effect allowed? Did the response deliver what was promised? Is there a record of what
was done, and on whose word?

For the enterprise, the result is governable agent writes, contracts that don't drift, and no vendor
lock-in. Everything is built on W3C and industry standards, with stdlib-only reference clients in
eight languages under Apache-2.0.

## 04 — How it fits the AI-readiness roadmap

This work complements a semantic layer rather than replacing one. The semantic layer defines
meaning for data at rest and for data products. JSON-RPC-LD and CPCP enforce that meaning at
the point of action, where agents read context and propose changes. Because MCP already speaks
JSON-RPC 2.0, the semantic extension lands on a wire format AI tooling already uses.

## 05 — Watch-outs

Both specifications are early. JSON-RPC-LD is at v0.2, and how clients discover SHACL shapes is
not yet standardized. CPCP is explicitly not an access-control system: it acts only after
authentication and authorization have approved the action, and it replaces neither. Adoption also
requires teams to author and maintain contexts and shapes, which is a real modeling investment.

## 06 — Recommendation

> **NEXT 90 DAYS**
>
> Pilot one PULL and one PUSH seam on a high-value agent write path. Measure
> refusals, retries and audit completeness before expanding.

---

Sources: [github.com/laquereric/json-rpc-ld](https://github.com/laquereric/json-rpc-ld) ·
[github.com/laquereric/coordination-protocol-contract-package](https://github.com/laquereric/coordination-protocol-contract-package)
