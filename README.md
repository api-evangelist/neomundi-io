# NeoMundi

<!-- API-EVANGELIST-PROVENANCE:BEGIN -->
> ### About this repository
>
> **This is not our API.** This repository is an independent, third-party profile of a company's
> **publicly available** API surface, maintained by [API Evangelist](https://apievangelist.com).
> API Evangelist does not operate, host, resell, or support this company's APIs, and is not
> affiliated with or endorsed by the company unless stated on the profile.
>
> **Where the information came from.** Everything here is assembled from material a member of the
> public can reach with a browser and no credentials — the company's own website, developer portal
> and documentation, the specifications it publishes for public use (OpenAPI, AsyncAPI, JSON Schema,
> `apis.json`, `llms.txt` and similar), its public repositories, and its public status, pricing and
> changelog pages. **Nothing here is obtained by breaching a system, defeating an access control, or
> using credentials of any kind.**
>
> **The rating is an independent assessment.** The Kin Score and Agent Readiness rating are
> independently calculated scores of a company's *public* API artifacts, produced by API Evangelist
> against a published rubric. They are not certifications, endorsements, security assessments, or
> audits, and they score published artifacts — not the quality, safety, or security of the software.
>
> **Corrections, re-scores, and removal are free.** No partnership, contract, or purchase is
> required, and you do not need to justify the request.
>
> - **Something wrong?** Open an issue on this repository, or email
>   [info@apievangelist.com](mailto:info@apievangelist.com).
> - **Published something new?** Ask for a re-score and we will re-run the rating.
> - **Want the listing taken down?** Say so and we will honor it. The profile is reduced to your
>   company name, a factual description, and a link to your own site, and the company is recorded as
>   **unrated** — never scored zero for having asked.
>
> **Response times.** Acknowledgement within **one business day**; removal or restriction within
> **two business days**; corrections and re-scores within **five business days**.
>
> **Not from the company, and here with a question?** You are welcome here — we would rather be the
> front line and point you the right way than have a good report go nowhere. What this repository
> can answer is narrow, though, so it is worth knowing who you are actually looking for:
>
> - **A question about how the API works, an account, billing, or a bug in the service** — that is
>   the company's own support, not us. We profile this API; we do not operate it and cannot see
>   your account.
> - **A bug in an open-source project we only catalog** — file it on that project's own repository.
>   This has happened with a real and correct bug report that reached us instead of the people who
>   could fix it, which helped nobody.
> - **Anything about this listing itself** — the description, the tags, the rating, a missing or
>   wrong artifact — is ours. Open an issue here.
> - **Not sure, or something general about API Evangelist or APIs.io** — open an issue on the
>   [APIs.io Inbox](https://github.com/api-search/inbox) and we will route it.
>
> **This repository contains no software, and we will never ask you to download anything.** There is
> no build, release, installer, or binary here — only text and machine-readable API descriptions, so
> there is nothing here that can be "corrupt" or need "repairing". Any issue, comment, or email
> claiming otherwise and offering a download link is not from us and is hostile. Do not follow the
> link; it is a lure. Report it to GitHub and, if you like, tell us at
> [info@apievangelist.com](mailto:info@apievangelist.com) so we can take it down.
>
> **On a security or compliance team?** Email
> [info@apievangelist.com](mailto:info@apievangelist.com) with *security* in the subject line and
> you will get a person, not a form. We will tell you exactly which public URLs this profile was
> built from so your team can see the same surface we did, and we will take the listing down on
> request while you work through it.
>
> Full detail: **[Where this data comes from](https://apievangelist.com/about/where-our-data-comes-from)**
<!-- API-EVANGELIST-PROVENANCE:END -->

NeoMundi measures AI executions at runtime. Its Runtime Measurement API takes a prompt/response pair an application already produced and returns a versioned, structured JSON observation: measured quality signals (stability, coherence, semantic risk, hallucination), measurement status, coverage and provenance, plus an advisory governance decision. A measurement can be turned into a signed, portable interoperability contract (Ed25519/JWS) that anyone can verify through a public endpoint without a key. Also offered: an SSE generation path, a Python SDK and a local MCP connector.

**Areas:** Company · Artificial Intelligence · AI Observability · AI Governance · LLM Evaluation · Measurements · Provenance

## NeoMundi on APIs.io

Everything profiled for NeoMundi is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/neomundi-io/](https://apis.io/providers/neomundi-io/)** — or go straight to one of the APIs or properties below.

### APIs (6)

- [NeoMundi Runtime Measurement API](https://apis.io/apis/neomundi-io/runtime-measurement-api/) — Measures AI executions submitted as prompt/response pairs and returns structured JSON observations with measurement coverage and provenance; can issue a…
- [NeoMundi Discovery API](https://apis.io/apis/neomundi-io/neomundi-io-discovery-api/) — Contracts, keys and schemas an integrator or an agent can read without a key.
- [NeoMundi Evidence API](https://apis.io/apis/neomundi-io/neomundi-io-evidence-api/) — Emit, fetch and publicly verify a signed Runtime Governance Contract.
- [NeoMundi Exports API](https://apis.io/apis/neomundi-io/neomundi-io-exports-api/) — Tier-gated exports of a recorded observation.
- [NeoMundi Measurement API](https://apis.io/apis/neomundi-io/neomundi-io-measurement-api/) — Submit an execution and receive a structured observation of it.
- [NeoMundi Operations API](https://apis.io/apis/neomundi-io/neomundi-io-operations-api/) — Service health and component status.

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [NeoMundi Measurement MCP](https://apis.io/servers/neomundi-io/neomundi-measurement-mcp/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [NeoMundi Agentic Access](https://apis.io/agentic-access/neomundi-io/neomundi-io-agentic-access/)

#### JSON Schema (10)

The data models the API reads and writes.

- [AuditVerificationVerdict](https://apis.io/schemas/neomundi-io/neomundi-io-audit-verification-verdict/)
- [EvidenceContract](https://apis.io/schemas/neomundi-io/neomundi-io-evidence-contract/)
- [HealthReport](https://apis.io/schemas/neomundi-io/neomundi-io-health-report/)
- [JsonWebKeySet](https://apis.io/schemas/neomundi-io/neomundi-io-json-web-key-set/)
- [MeasurementRequest](https://apis.io/schemas/neomundi-io/neomundi-io-measurement-request/)
- [MeasurementResponse](https://apis.io/schemas/neomundi-io/neomundi-io-measurement-response/)
- [NeoMundi Runtime Governance Contract](https://apis.io/schemas/neomundi-io/neomundi-io-rgc-contract/)
- [StreamEvent](https://apis.io/schemas/neomundi-io/neomundi-io-stream-event/)
- [StreamRequest](https://apis.io/schemas/neomundi-io/neomundi-io-stream-request/)
- [VerificationVerdict](https://apis.io/schemas/neomundi-io/neomundi-io-verification-verdict/)

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Neomundi Io Context](https://apis.io/jsonld/neomundi-io/neomundi-io-context/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [NeoMundi API Rules](https://apis.io/rules/neomundi-io/neomundi-io-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [NeoMundi Authentication](https://apis.io/security/neomundi-io/neomundi-io-authentication/)
- [NeoMundi Domain Security](https://apis.io/security/neomundi-io/neomundi-io-domain-security/)

#### Rate limits (1)

Published request limits.

- [NeoMundi Rate Limits](https://apis.io/rate-limits/neomundi-io/neomundi-io-rate-limits/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://neomundi.io)
- [Documentation](https://github.com/neomundi-io/neomundi-runtime-measurement/blob/main/QUICKSTART.md)
- [Sign up](https://controltower.neomundi.io/welcome)
- [Terms of service](https://neomundi.io/legal/)
- [Privacy policy](https://neomundi.io/privacy-policy/)
- [GitHub](https://github.com/neomundi-io/)

## API Evangelist rating

**Kin Score 55.9** — strong · rubric 0.44.1 · scored 2026-12-29

| Facet | Score |
|---|---|
| Discoverability | 81.7 |
| Contract quality | 74.0 |
| Contract governance | 79.1 |
| Operational transparency | 28.6 |
| Developer ergonomics | 45.8 |
| Access clarity | 27.7 |

**Agent readiness 52.8** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | unknown |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | verified |
| Rate Limit Signal | verified |
| Event Surface Described | — |
| Agent Skills | documented (partial credit) |
| Well Known Catalog | yes |
| Consent Identity | signal |
| Agent Card | conformant |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |
| MCP Tool Quality | na |
| Onboarding Descriptor | — |
| Dns Aid Index | na |
| Markdown Negotiation | na |
| Unattended Agent Grants | na |
| Oss Agent Tooling | na |
| Cli | na |
| Oss License Coverage | na |
| Usage API | na |
| MCP Registry Listing | na |
| Model Metadata | na |
| Per Operation Cost Declared | full |
| Ratelimit Headers Declared | na |

**Regulatory alignment 23.6** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/neomundi-io/](https://apis.io/providers/neomundi-io/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for NeoMundi: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/neomundi-io/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
