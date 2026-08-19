# Defining Data-Driven Software Development

A **citation** for the O'Reilly report authored by **Eric Laquer**.

> This repository does **not** host the report — the work is copyrighted. It points
> to the official source and records the reference.

## Reference

| Field | Value |
|---|---|
| **Title** | Defining Data-Driven Software Development — *Developing on a Multi-Model Database Management System* |
| **Author** | Eric Laquer |
| **Publisher** | O'Reilly Media, Inc. |
| **Edition** | First Edition, February 2017 |
| **Length** | 50 pages |
| **ISBN** | 978-1-491-97925-9 |
| **Copyright** | © 2017 MarkLogic Corporation. All rights reserved. |

## About

A short O'Reilly report on what it means for software to be *data-driven* — placing
the data model of a multi-model database management system at the center of the
design, and the engineering practices that follow from that stance.

## Where to read it

- O'Reilly catalog (by ISBN **978-1-491-97925-9**): <https://www.oreilly.com/library/view/defining-data-driven-software/9781491979259/>
- O'Reilly search: <https://www.oreilly.com/search/?q=Defining+Data-Driven+Software+Development>

## Table of contents

- **Preface** — About This Report
- **Chapter 1** — Introduction
- **Chapter 2** — Data Is Knowledge
- **Chapter 3** — What Software Developers Want
- **Chapter 4** — What DBAs Want
- **Chapter 5** — What the SysAdmin Wants
- **Chapter 6** — Compliance — Risk-Management Perspective
- **Chapter 7** — What the Analyst Wants
- **Chapter 8** — Focus on the Data
- **Conclusion**

## Chapter-by-chapter summary

> These are **original editorial summaries** (paraphrase, in my own words) to aid
> navigation — the report's text is **not** reproduced. © 2017 MarkLogic Corporation / O'Reilly Media.

**Preface — About This Report.** Frames the question every developer faces — is it worth learning yet another technology? — and argues a mature *multi-model* database is a durable bet. Sets the thesis: developers gain agility by working with data in its native forms (text, JSON, XML, binary) instead of decomposing conceptual models into tables and waiting on a separate DBA organization for approval.

**Chapter 1 — Introduction.** Diagnoses the cost of *point solutions* and polyglot sprawl: bolting on a separate tool for each need (search, semantics, analytics, in-memory), each bringing its own security plan, synchronization burden, and maintenance. Uses a DevOps analogy to argue for collapsing those silos — one multi-model database can address many needs at once.

**Chapter 2 — Data Is Knowledge.** Surveys the capabilities a modern data infrastructure should support *natively* — documents, semantic triples, bitemporal history, geospatial, and full-text search — and why having them integrated (rather than in separate stores) is what turns raw data into queryable knowledge.

**Chapter 3 — What Software Developers Want.** The developer wish-list: *selective* schemas (none when you want flexibility, strict when you want rigor) and a single system that stores JSON/XML/text/CSV/RDF/binary behind a common interface — simplifying application code versus stitching multiple stores together.

**Chapter 4 — What DBAs Want.** The DBA lens: how are schema changes handled over time, can the application tolerate a mixture of schemas, and does the DBMS provide high availability and fault tolerance? Argues the answers are as much *organizational* as technical, requiring cross-team cooperation.

**Chapter 5 — What the SysAdmin Wants.** Operations concerns: software-defined infrastructure, DevOps/serverless automation, tiered storage (fast-and-costly for new, slow-and-cheap for archive), and *architectural simplicity* — fewer moving parts than polyglot persistence means fewer things to deploy, break, and maintain.

**Chapter 6 — Compliance / Risk-Management Perspective.** The GRC/ERM view: redaction and field-level security, encryption-at-rest, and bitemporal data for reconstructing a system's past states. Compliance must hold uniformly, and a database with these features built in both strengthens the guarantees and speeds delivery.

**Chapter 7 — What the Analyst Wants.** Data outlives any single transaction, and analysts work with the same data the applications produce. Semantic triples and ontological inquiry let an organization ask higher-level questions ("Who are our real customers?") that traditional stores struggle to answer.

**Chapter 8 — Focus on the Data.** Encourages investing in deep skill with whatever data tools you choose: a multi-model database runs your procedures at whatever scale you need — one API call can fan out across many servers and cores — so the same skills keep paying off as systems grow.

**Conclusion.** Agility is for developers, not just software. Value comes from solving business problems, not wiring components together; the more your tools let you focus on that, the better. "Listen to what the data is saying."

---

_The report itself is © MarkLogic Corporation / O'Reilly Media, Inc. and is not
redistributed in this repository. This README is a bibliographic reference only._
