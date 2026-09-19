---
title: "Bringing Semantics to the API Layer"
subtitle: "How JSON-RPC-LD and CPCP carry meaning, validation and accountability to the seam where AI agents act on systems of record"
---

# Bringing Semantics to the API Layer

**Executive summary — September 2026.**

Semantic layers define what enterprise data means, but that meaning is lost when an agent
calls an API. JSON-RPC-LD puts meaning into every message, and CPCP turns agent reads and
writes into versioned, checkable contracts. Both are early-stage and worth a focused pilot.

## Reference

| | |
|---|---|
| **Title** | Executive Summary — Bringing Semantics to the API Layer |
| **Author** | Eric Laquer |
| **Date** | September 2026 |
| **Type** | Executive summary (draft) |
| **Original** | [`semantic-api-executive-summary.pdf`](semantic-api-executive-summary.pdf) |

Projects:

- <https://github.com/laquereric/json-rpc-ld>
- <https://github.com/laquereric/coordination-protocol-contract-package>

## Contents of this folder

| File | What it is |
|---|---|
| [`semantic-api-executive-summary.pdf`](semantic-api-executive-summary.pdf) | The original 5-page PDF, unmodified |
| [`executive-summary.md`](executive-summary.md) | The prose text, extracted (sections 01–06) |
| [`figures/`](figures/) | The figure, extracted as images, plus a text transcript |

The source PDF interleaves two things: a six-section prose summary (pages 1 and 5) and a
three-page infographic, *Figure 1 — The semantic API stack* (pages 2–4). Those are split
apart here: prose in `executive-summary.md`, figure in `figures/`.

### Figures

| File | Covers |
|---|---|
| [`figures/figure-1-semantic-api-stack-full.png`](figures/figure-1-semantic-api-stack-full.png) | The whole figure, three panels stacked |
| [`figures/figure-1a-the-gap.png`](figures/figure-1a-the-gap.png) | Panel 01 — the gap between two common pictures |
| [`figures/figure-1b-semantic-api-stack.png`](figures/figure-1b-semantic-api-stack.png) | Panel 02 — the semantic API stack |
| [`figures/figure-1c-contracts-and-value.png`](figures/figure-1c-contracts-and-value.png) | Panels 03–05 — same call two contracts, four questions, why it matters |
| [`figures/figure-1-text.md`](figures/figure-1-text.md) | Text transcript of every panel |

The figure is vector art in the source PDF, with no embedded raster images; the PNGs were
rendered from the PDF pages at 200 dpi and cropped to the content.

## The argument in one line

Meaning belongs on the wire, not only in the warehouse — at the exact seam where
non-deterministic agents touch deterministic systems of record.

**Next 90 days:** pilot one PULL and one PUSH seam on a high-value agent write path.
Measure refusals, retries and audit completeness before expanding.
