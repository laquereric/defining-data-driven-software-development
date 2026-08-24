---
title: "The Magentic Stack"
subtitle: "Rails as AI Wrapper"
---

# The Magentic Stack

**Rails as AI Wrapper.**

Project: <https://github.com/laquereric/magentic-stack>

## Objectives

The Magentic Stack integrates several time-proven technologies into a platform
capable of:

| | Objective | Mechanism |
|---|---|---|
| 1 | **AI code generation speed** | Rails: convention over configuration |
| 2 | **Rigorous guardrails** | Enforced CPCP LLM effect contracts |
| 3 | **Efficient LLM routing** | SwitchYard (NVIDIA NeMo) |
| 4 | **Efficient tool calling** | NOOA (NVIDIA) — post MCP/SKILLS discovery |
| 5 | **Effective code generation** | Reuse: baseline images, thin layers |
| 6 | **Safety through strong typing** | SHACL, Profile 9 ACIA |
| 7 | **Advanced data management** | RDF graph, SPARQL |

## The position

Position **Rails as the crunchy center**, and **Rails developers as keepers of
efficiency and maintainers of guardrails**.

Andrej Karpathy's *Software 2.0* (2017) argued that neural networks are a new
kind of software, written in weights rather than in code.
<https://karpathy.medium.com/software-2-0-a64152b37c35>

AI is now making Software 3.0 complexity possible. Rails already knows how to
scale the **deterministic plane**. Let it.

Rails rules determinism through MVC structure, while CPCP contracts define the AI
context and effect surfaces. MCP and SKILLS discovery are eliminated in favour of
stability, control and efficiency.

![The Magentic Stack: Rails as the deterministic plane, CPCP as the contract seam](MagenticStack.png)

The division of labour is the whole idea:

- **Deterministic plane** — Rails. Explainable, testable, boring on purpose.
- **Non-deterministic plane** — the model. Powerful, opaque, fenced.
- **The seam between them** — a typed contract, not a convention.

An emergent system is complex overall yet explainable at a defined deterministic
plane. Causation is explicit there and opaque above it. Every seam below exists
to keep that line legible.

## 1. AI code generation speed

<https://rubyonrails.org/ai>

Convention over configuration is what makes a generated Rails app predictable
enough for a model to write and a human to review. The stack extends that to the
image: a generated app is a **thin layer** on a base that already carries Ruby,
the OS packages and the whole stock Rails 8 gem surface.

The consequence is measurable. Rebuilding an app after a source change:

| App | Source | First build | Update |
|---|---|---|---|
| `magenticmarket.ai` | `magentic-market-ai-site` | 9 s | **3.4 s** |
| `stewardshiptranslation.com` | `app-oriented-translation` | 3 s | **3.3 s** |

Nothing is re-derived: no Ruby, no packages, no gem tree. Updating one app
rebuilds nothing else — not the base, not a sibling app.

## 2. Rigorous guardrails

Container boundaries with typed calls.

The agent reaches durable state through exactly one surface: the CPCP seam at
`POST /_cpcp/rpc`. BACK is the **sole writer**. The agent proposes an effect; BACK
validates and commits it. **The agent cannot mark an effect committed.**

A request without an `operationId`, or with missing parameters, is refused and
not written. Unknown operations are rejected. Bogus routes 404. That property is
not asserted — it is proven by a boundary test that tries each of those and
checks nothing landed.

Isolation is structural rather than promised. The cognition container is
**distroless**: `/bin` and `/usr/bin` hold a Python interpreter and glibc
utilities and nothing else — no shell, no package manager, no compiler. Code
execution there has no `/bin/sh` to reach for.

## 3. Efficient LLM routing

NVIDIA NeMo SwitchYard: <https://github.com/NVIDIA-NeMo/Switchyard>

SwitchYard is the pod's LLM plane. It holds every provider key, so **the agent
holds no credential and names no model** — it asks for a completion and SwitchYard
decides where that goes.

Routing is **content-blind**: the decision is made from declared capability and
price, not by reading the prompt. No model sees the text in order to choose where
the text should go.

Remote calls pass an egress gate — HTTPS only, origin allowlisted, path prefix
checked. A local model bypasses the gate entirely and is deliberately absent from
the allowlist, because nothing leaves the device and there is no egress decision
to make.

## 4. Efficient tool calling

NVIDIA NOOA: <https://github.com/NVIDIA-NeMo/labs-OO-Agents> ·
Terret: <https://github.com/terret-org/terret>

A NOOA agent is an ordinary object. Fields are state, the docstring is the
prompt, the typed return is the contract, and an empty method body is the LLM
loop. There is no discovery round-trip and no tool registry to drift: the
contract is the type.

This is what "post MCP/SKILLS" means in practice — not a rejection of the idea of
tools, but a refusal to spend a network round-trip and a schema negotiation on
something the type system already states.

## 5. Effective code generation: reuse

Reuse here means two different things, and conflating them costs time.

**Source-code consistency** — *build on proven.* A thin layer never re-derives the
bundle, the gems or the OS packages. This is the developer-effort saving, and it
is what makes the 3-second update possible.

**Behavioural consistency** — *use the library, do not regenerate.* A surface calls
the shared library rather than reimplementing it, so behaviour matches because it
is literally the same code path.

The second is the stronger claim, and it is checkable. The stewardship board is
rendered live by the Rails host through the same code the offline build script
uses. Both produce ACIA digest `sha256:92d0e6d9…` — byte-identical. Same library,
same document, no drift.

A third property, **artifact identity** — a name that survives leaving the host —
is a separate problem and is not yet solved. Local image ids are reassigned on
every build, so they identify nothing durable. Until that is addressed, a base is
referenced by tag, and a rollback story should not be claimed.

## 6. Safety through strong typing

Typing is enforced at three levels, and each refuses rather than degrades.

**Shape.** SHACL validates RDF before it is accepted as semantic truth.

**Vocabulary.** Profile 9 ACIA is a **closed** vocabulary: a fixed set of semantic
roles, content roles, layout kinds and behaviour kinds. A document naming a term
outside it is refused, not rendered approximately.

**Boundary.** Every tool, harness and grammar boundary returns a never-raise
envelope — `{ ok: true, … }` or `{ ok: false, reason:, because: }`. A refusal
carries a machine-readable reason and a human-readable because. Nothing throws
across a seam, and nothing silently succeeds.

The pattern is load-bearing rather than stylistic: a green envelope that cannot
distinguish "this is sound" from "you have a rollback point" is how false
confidence enters a system.

## 7. Advanced data management

RDF graph and SPARQL, behind BACK.

**Direction matters, and it is easy to state backwards.** Every node in the graph
references a Rails model — a class or an instance. Node identity is
`(model class, primary key)`, triples are re-derived from the record by a
per-model declaration, and node identity resolves back to an ActiveRecord
instance.

So the graph holds nothing that is not already grounded in a Rails model. **BACK's
store is the authority; the graph is a projection of it.** RDF is where semantics
live — shape validation, provenance edges, and queries the relational store cannot
express — not where durability lives.

### Status, honestly

This document describes a design, and parts of it run today while parts do not.
The distinction is worth keeping:

| Component | Status |
|---|---|
| Rails app, CPCP seam, sole-writer property | **Runs.** Boundary test passing |
| SwitchYard routing, egress gate, key isolation | **Runs.** Live against a remote provider |
| NOOA cognition through the seam | **Runs.** Commits via `/_cpcp`, zero errors |
| Baseline images + thin layers | **Runs.** Two apps, 3-second updates |
| Graph container | **Deployed, empty.** The projection is not wired |
| Graph as a reconstructable projection | **Not yet.** No whole-store replay exists |

A store that is deployed but holds nothing is topology, not truth. Saying so is
cheaper than discovering it later.
