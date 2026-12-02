# Claix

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

Claix is a Madrid-based B2B company whose home product, Claix Retrieve, is a controlled data retrieval layer for AI agents: it connects read-only to a customer's relational database, lets each agent query only the tables and columns its routes allow, and returns typed answers (POST /retrieve/{agent_name}) with every query traced. Claix Guard checks a proposed INSERT, UPDATE or DELETE against active permissions and returns allow, deny or needs_approval without executing it. Both are exposed via REST (OpenAPI 3.0.3), a hosted MCP server and a native A2A agent. The separate, older product Claix Ingest converts PDF, Excel, Word, image and audio documents into schema-validated JSON. Pay-as-you-go in euros, with a BYOK mode.

**Areas:** Document Processing · Data Extraction · Document Intelligence · PDF · Excel · OCR · Structured Data · AI Agents · MCP · A2A · Spain · Company

## Claix on APIs.io

Everything profiled for Claix is published on APIs.io rather than in this repository. Start at the provider page — **[apis.io/providers/claix-dev/](https://apis.io/providers/claix-dev/)** — or go straight to one of the APIs or properties below.

### APIs (18)

- [Claix MCP Server](https://apis.io/apis/claix-dev/claix-mcp-server/) — Hosted, remote Model Context Protocol server (Streamable HTTP and legacy SSE) exposing the REST contract as dot-named tools - claix.schemas.*,…
- [Claix A2A Agent](https://apis.io/apis/claix-dev/claix-a2a-agent/) — Native Agent-to-Agent (A2A 0.3) JSON-RPC agent at /a2a with a public agent card at /.well-known/agent-card.json declaring 20 skills, each bound by the…
- [Claix Documento a JSON API](https://apis.io/apis/claix-dev/claix-dev-documento-a-json-api/) — Extracción de datos estructurados a partir de documentos de texto (.docx, .txt, .md, .rtf)
- [Claix Espacios de Conocimiento API](https://apis.io/apis/claix-dev/claix-dev-espacios-de-conocimiento-api/) — Creación y borrado de espacios de conocimiento, y preguntas cruzadas sobre todos los documentos vigentes agrupados en uno de ellos. El formato de entrada y…
- [Claix Excel a JSON API](https://apis.io/apis/claix-dev/claix-dev-excel-a-json-api/) — Conversión de archivos Excel/CSV a JSON estructurado
- [Claix Imagen a JSON API](https://apis.io/apis/claix-dev/claix-dev-imagen-a-json-api/) — Extracción de datos estructurados a partir de imágenes (.jpeg, .jpg, .png, .webp, .heic, .heif)
- [Claix JSON a Excel API](https://apis.io/apis/claix-dev/claix-dev-json-a-excel-api/) — Conversión de datos JSON a archivos Excel binarios
- [Claix Modo Agente API](https://apis.io/apis/claix-dev/claix-dev-modo-agente-api/) — Extracción estructurada más razonamiento semántico en una sola llamada. Requiere schema con is_agent_mode activado y agent_definition configurada. URLs…
- [Claix PDF a JSON API](https://apis.io/apis/claix-dev/claix-dev-pdf-a-json-api/) — Extracción de datos estructurados a partir de archivos PDF
- [Claix Schemas API](https://apis.io/apis/claix-dev/claix-dev-schemas-api/) — Consulta de los schemas creados en la cuenta
- [Claix Texto a JSON API](https://apis.io/apis/claix-dev/claix-dev-texto-a-json-api/) — Extracción de datos estructurados a partir de texto plano, HTML o XML ya procesado (campo content, sin archivo)
- [Claix Ventana de Contexto API](https://apis.io/apis/claix-dev/claix-dev-ventana-de-contexto-api/) — Consulta de contenido bruto, preguntas o borrado de un documento persistido (markdown_content) identificado por document_id. URLs públicas: GET…
- [Claix Audio a JSON API](https://apis.io/apis/claix-dev/claix-dev-audio-a-json-api/) — Extracción de datos estructurados a partir de audio hablado (.mp3, .wav, .m4a, .ogg)
- [Claix Markdown API](https://apis.io/apis/claix-dev/claix-dev-markdown-api/) — Conversión de archivos a Markdown, sin schema. Mismos formatos que los endpoints de extracción a JSON. space_id es opcional. PDF digital, Excel, documentos…
- [Claix Agents API](https://apis.io/apis/claix-dev/claix-dev-agents-api/) — Create, edit and pause Retrieve agents (response mode, call limits, scope).
- [Claix Guards API](https://apis.io/apis/claix-dev/claix-dev-guards-api/) — Check a proposed SQL write before your app runs it. URL: POST /check-sql. Response includes allowed, needs_approval and verdict (allow | deny |…
- [Claix Retrieve API](https://apis.io/apis/claix-dev/claix-dev-retrieve-api/) — Ask a Claix Retrieve agent. URL: POST /retrieve/{agent_name}.
- [Claix Routes API](https://apis.io/apis/claix-dev/claix-dev-routes-api/) — CRUD for Retrieve routes (tables/columns + rules, or fixed SELECT).

### Published properties

Each property below is a page on APIs.io carrying the machine-readable artifact and what it says.

#### AsyncAPI (1)

Event-driven and webhook contracts.

- [Claix Dev Webhooks](https://apis.io/asyncapis/claix-dev/claix-dev-webhooks/)

#### MCP servers (1)

Model Context Protocol servers that expose the API to agents.

- [claix](https://apis.io/servers/claix-dev/claix/)

#### Agentic access (1)

Which operations an agent can call, which act, and which need a human in the loop.

- [Claix Agentic Access](https://apis.io/agentic-access/claix-dev/claix-dev-agentic-access/)

#### JSON Schema (41)

The data models the API reads and writes.

- [AddSpaceRequest](https://apis.io/schemas/claix-dev/claix-dev-add-space-request/)
- [AddSpaceSuccessResponse](https://apis.io/schemas/claix-dev/claix-dev-add-space-success-response/)
- [AgentRequest](https://apis.io/schemas/claix-dev/claix-dev-agent-request/)
- [AgentSuccessResponse](https://apis.io/schemas/claix-dev/claix-dev-agent-success-response/)
- [AudioJsonRequest](https://apis.io/schemas/claix-dev/claix-dev-audio-json-request/)
- [AudioJsonSuccessResponse](https://apis.io/schemas/claix-dev/claix-dev-audio-json-success-response/)
- [CheckSqlRequest](https://apis.io/schemas/claix-dev/claix-dev-check-sql-request/)
- [CheckSqlSuccessResponse](https://apis.io/schemas/claix-dev/claix-dev-check-sql-success-response/)
- [CreateSchemaRequest](https://apis.io/schemas/claix-dev/claix-dev-create-schema-request/)
- [CreateSchemaResponse](https://apis.io/schemas/claix-dev/claix-dev-create-schema-response/)
- [CreateSpaceSuccessResponse](https://apis.io/schemas/claix-dev/claix-dev-create-space-success-response/)
- [DeleteSchemaRequest](https://apis.io/schemas/claix-dev/claix-dev-delete-schema-request/)
- [DeleteSchemaResponse](https://apis.io/schemas/claix-dev/claix-dev-delete-schema-response/)
- [DocJsonRequest](https://apis.io/schemas/claix-dev/claix-dev-doc-json-request/)
- [DocJsonSuccessResponse](https://apis.io/schemas/claix-dev/claix-dev-doc-json-success-response/)
- [ExcelJsonRequest](https://apis.io/schemas/claix-dev/claix-dev-excel-json-request/)
- [ExcelJsonSuccessResponse](https://apis.io/schemas/claix-dev/claix-dev-excel-json-success-response/)
- [GetDocumentSuccessResponse](https://apis.io/schemas/claix-dev/claix-dev-get-document-success-response/)
- [ImgJsonRequest](https://apis.io/schemas/claix-dev/claix-dev-img-json-request/)
- [ImgJsonSuccessResponse](https://apis.io/schemas/claix-dev/claix-dev-img-json-success-response/)
- [JsonExcelArrayRequest](https://apis.io/schemas/claix-dev/claix-dev-json-excel-array-request/)
- [JsonExcelEnvelopeRequest](https://apis.io/schemas/claix-dev/claix-dev-json-excel-envelope-request/)
- [JsonExcelMultipartRequest](https://apis.io/schemas/claix-dev/claix-dev-json-excel-multipart-request/)
- [JsonExcelSingleObjectRequest](https://apis.io/schemas/claix-dev/claix-dev-json-excel-single-object-request/)
- [MarkdownContentRequest](https://apis.io/schemas/claix-dev/claix-dev-markdown-content-request/)
- …and 16 more published on APIs.io

#### JSON-LD (1)

Linked-data contexts for the provider's vocabulary.

- [Claix Dev Context](https://apis.io/jsonld/claix-dev/claix-dev-context/)

#### Overlays (1)

OpenAPI overlays, including conversational phrasing for each operation.

- [Claix Servers Overlay](https://apis.io/overlays/claix-dev/claix-dev-servers-overlay/)

#### Governance rules (1)

Spectral rulesets for the provider's contracts.

- [Claix API Rules](https://apis.io/rules/claix-dev/claix-dev-rules/)

#### Security (2)

Authentication, trust centre, and vulnerability disclosure.

- [Claix Authentication](https://apis.io/security/claix-dev/claix-dev-authentication/)
- [Claix Domain Security](https://apis.io/security/claix-dev/claix-dev-domain-security/)

#### Plans and pricing (1)

Published plans, tiers and prices.

- [Claix Plans Pricing](https://apis.io/plans/claix-dev/claix-dev-plans-pricing/)

#### Rate limits (1)

Published request limits.

- [Claix Rate Limits](https://apis.io/rate-limits/claix-dev/claix-dev-rate-limits/)

#### FinOps (1)

What the API costs to run, by operation.

- [Claix Finops](https://apis.io/finops/claix-dev/claix-dev-finops/)

## Where to find this API

Links to the company's own pages. This repository publishes no copy of their specifications — the canonical document is theirs and lives at the URLs below.

- [Website](https://www.claix.dev/)
- [Documentation](https://www.claix.dev/documentation/excel-to-json)
- [Getting started](https://www.claix.dev/documentation/sdks)
- [API reference](https://www.claix.dev/documentation/excel-to-json)
- [Sign up](https://www.claix.dev/register)
- [Blog](https://www.claix.dev/blog)
- [Terms of service](https://www.claix.dev/terms)
- [Privacy policy](https://www.claix.dev/privacy)

## API Evangelist rating

**Kin Score 53.4** — developing · rubric 0.25.0 · scored 2026-10-23

| Facet | Score |
|---|---|
| Discoverability | 75.0 |
| Contract quality | 56.5 |
| Contract governance | 18.2 |
| Operational transparency | 28.9 |
| Developer ergonomics | 61.3 |
| Access clarity | 55.3 |

**Agent readiness 41.9** — agent-ready (gated down from agent-native)

| Agent-readiness dimension | Result |
|---|---|
| Spec Presence | yes |
| Agentic Access | — |
| Reversibility Documented | — |
| MCP Server | documented (partial credit) |
| Auth Clarity | bearer (partial credit) |
| Idempotency | — |
| Error Semantics | verified |
| OpenAPI Examples | partial |
| Rate Limit Signal | documented (partial credit) |
| Event Surface Described | yes |
| Agent Skills | derived (partial credit) |
| Well Known Catalog | — |
| Consent Identity | — |
| Agent Card | conformant |
| Dry Run Mode | — |
| Delegated Identity | — |
| Protected Resource Metadata | — |
| Dynamic Client Registration | — |
| Agentic Commerce | — |
| Pagination Ratio | na |
| Operation Distinctiveness | distinct |

**Regulatory alignment 36.3** — Horizontal (data, software, accessibility, platform)

The rubric is published at [github.com/api-evangelist/kin-score](https://github.com/api-evangelist/kin-score). The per-check breakdown behind these numbers — which checks were earned, partial or missed — along with score history and how this provider compares to its peers, is available at [apis.io/providers/claix-dev/](https://apis.io/providers/claix-dev/).

## How this profile is made

API Evangelist profiles a company's public API surface the way a developer would find it: the website, developer portal and documentation, the specifications it publishes, its public repositories, and its pricing, status and changelog pages. From that it derives the properties above — contracts split per API, workflows, schemas, collections, governance rules, plans and rate limits — and scores them against the published [Kin Score rubric](https://github.com/api-evangelist/kin-score).

The artifacts are published on [APIs.io](https://apis.io), not in this repository. This repository is the public record for Claix: the place to say something is wrong, missing or out of date, and to ask for a re-score or a removal.

## Open an issue

- **Something about this listing** — a wrong description, a missing API, a stale artifact or a question about the rating: [open an issue on this repository](https://github.com/api-evangelist/claix-dev/issues/new).
- **A new API, or one that is not in the catalog yet** — [submit it on APIs.io](https://apis.io/add/).
- **Anything else** — [the APIs.io inbox](https://github.com/api-search/inbox/issues/new) or [info@apievangelist.com](mailto:info@apievangelist.com).
