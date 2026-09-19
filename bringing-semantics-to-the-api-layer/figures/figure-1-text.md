# Figure 1 — text transcript

Full text of the "API-layer semantics" figure, transcribed so the panels stay searchable and
accessible. The figure itself is three pages of the source PDF; each heading below names the
image file that carries it.

---

## Poster header — `figure-1a-the-gap.png`

**API-LAYER SEMANTICS** · **[ JSON-RPC-LD + CPCP ]**

### Meaning belongs on the wire, not only in the *warehouse*.

Meaning, validation and accountability at the exact seam where non-deterministic agents
touch deterministic systems of record.

### 01 — The gap between two common pictures

| THE DATA-PLATFORM VIEW | THE INTEGRATION VIEW |
|---|---|
| **Semantic layer as a prism** | **MCP vs API** |
| Domains flow through a platform hub into a semantic layer, which publishes data products that agents reach over MCP. | MCP standardizes how AI apps discover tools, resources and prompts; APIs carry REST/JSON between services underneath. |
| → Meaning is defined upstream, for data at rest. | → Both define how to call, not what a payload means. |

> ⚠ **The unguarded seam.** When an agent crosses the API boundary, structure travels but
> meaning, validity and intent do not.

---

## 02 — The semantic API stack — `figure-1b-semantic-api-stack.png`

**NON-DETERMINISTIC · AI agents & MCP hosts**
Propose actions, can be wrong, retry.

↓

**GATE · RUNS FIRST**
Authentication & authorization. Existing systems grant the right to act. CPCP runs alongside
them and replaces neither.

↓

**THE GRANT · CPCP — Coordination-Protocol-Contract-Package**
The affordance a deterministic system grants a non-deterministic one: a semantic
compatibility and effect guardrail, packaged to be versioned and deployed.

- **PULL · read** — Reads grounded Context by following linked references. Costs nothing,
  promises nothing.
- **PUSH · write** — Writes a typed, closed-shape Effect carrying an `operationId`, the actor's
  stated intent.
- **PACKAGE · deploy** — A versioned Git repo: descriptor, client examples and a runnable demo
  pod.

↓ *layered on · depends on, never restates*

**THE SHAPES · JSON-RPC-LD — A Linked Data extension of JSON-RPC 2.0**
The base protocol. No unconstrained data types: every term is defined by a context and
validated against shapes.

- **JSON-RPC 2.0** — The envelope: method, params, result, id. The same wire format MCP uses.
- **+ JSON-LD `@context`** — Mandatory in every request and response. Maps each term to a global
  IRI.
- **+ SHACL shapes** — The mandated validation mechanism; each server or profile supplies its
  shapes.

↓

**DETERMINISTIC · Systems of record**
One writer, one shape, one journal: domains, platform hub, data products.

---

## 03 — Same call, two different contracts — `figure-1c-contracts-and-value.png`

**BEFORE · PLAIN JSON-RPC 2.0**

```json
{
  "jsonrpc": "2.0",
  "method": "getUser",
  "params": {
    "userId": 123
  },
  "id": 1
}
```

`userId` means whatever two teams agreed on, and an agent can only guess.

**AFTER · JSON-RPC-LD**

```json
{
  "jsonrpc": "2.0",
  "method": "getUser",
  "params": {
    "@context": {
      "User": "http://example.org/User",
      "userId": "http://example.org/User#id"
    },
    "@type": "User",
    "userId": 123
  },
  "id": 1
}
```

Every term resolves to a global identifier, and a SHACL shape states what is valid.

## 04 — Four questions answered at the seam

| MEANING | ADMISSIBILITY | FULFILMENT | RECORD |
|---|---|---|---|
| Does the payload mean what its contract declares? | Is the requested effect one this seam admits? | Does the response carry what the operation promised? | What was done, and on whose word, readable afterwards? |

## 05 — Why it matters for enterprise AI

- **Governable agent writes** — Closed-shape Effects refuse malformed writes with typed errors.
  An `operationId` makes a retry the same write, not a duplicate.
- **Contracts that don't drift** — Each grant ships as a versioned, deployable package that can be
  pinned and audited.
- **Open standards, no lock-in** — Built on JSON-RPC 2.0, W3C JSON-LD 1.1 and SHACL. Reference
  clients in eight languages. Apache-2.0.

> **WATCH-OUTS** — Early-stage specifications (JSON-RPC-LD v0.2). Shape discovery is not yet
> standardized. CPCP is a guardrail, not a security boundary.

> **RECOMMENDED NEXT STEP** — Pilot one PULL and one PUSH seam on a high-value agent write path.

---

Sources: github.com/laquereric/json-rpc-ld · github.com/laquereric/coordination-protocol-contract-package — Sept 2026
