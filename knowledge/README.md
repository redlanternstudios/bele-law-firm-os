# RAG Knowledge Base Guide

## Purpose

This directory defines how to ingest, chunk, retrieve, and maintain firm-level knowledge for Bele Law Firm OS. The source packet remains the canonical source for firm facts. Derived files must not silently upgrade evidence or introduce unsupported operational details.

## Corpus layout

| Path | Purpose | Authority |
| --- | --- | --- |
| `/context/bele-law-context-packet.md` | Canonical firm context, evidence tags, public sources, unresolved gaps | Highest |
| `/knowledge/README.md` | Chunking, metadata, ingestion, evaluation, updates | Process guidance |
| `/knowledge/knowledge-map.md` | Topic taxonomy and retrieval routing | Derived navigation |
| `/knowledge/assistant-operating-rules.md` | Safety, privacy, legal, and communication constraints | Operational policy |

Do not create client, contact, lead, or matter knowledge files here. Store no client content in this repository.

## Ingestion pipeline

1. **Discover:** enumerate only approved firm-level source files. Exclude `.env*`, credential files, local databases, logs, uploads, client folders, matter folders, and generated artifacts containing user data.
2. **Parse:** preserve Markdown headings, paragraphs, tables, list hierarchy, hyperlinks, and evidence tags. Do not flatten tables into ambiguous prose.
3. **Normalize:** normalize whitespace and Unicode without changing legal wording, dates, names, numbers, citations, or source links.
4. **Segment:** split on semantic boundaries, not arbitrary character windows.
5. **Annotate:** attach the metadata schema below to every chunk.
6. **Embed and index:** use the embedding model configured outside the repository. Record model/version and indexing timestamp in the external index, not in source text.
7. **Validate:** test retrieval for both positive and negative cases, especially [I]/[Gap], legal-advice boundaries, and no-client-data constraints.
8. **Refresh:** re-index changed source files; retire stale chunks by stable source path and content hash.

## Chunking guidance

- Target approximately 300–700 tokens per chunk; allow 100–900 tokens when needed to preserve meaning.
- Use heading-aware parent/child chunking. A child chunk should retain its section title and parent topic in metadata.
- Keep each table together when practical. If a table must be split, repeat its column headers and retain row context.
- Keep each practice area, staff profile, intake stage, and unresolved-gap group as separate semantic units.
- Do not split a sentence, evidence label, source URL, or qualification from the fact it qualifies.
- Keep [V], [I], and [Gap] labels attached to every statement or row they govern.
- Create a small overlap only where a split would otherwise sever a direct reference; do not duplicate whole paragraphs.
- Never merge verified facts with inferred facts in one chunk if that could obscure their different confidence levels.

## Required chunk metadata

Each indexed chunk should carry:

| Field | Type | Rule |
| --- | --- | --- |
| `document_id` | string | Stable ID, e.g. `bele-law-context-packet` |
| `source_path` | string | Repository-relative path |
| `section_path` | string[] | Full heading ancestry |
| `chunk_id` | string | Stable deterministic ID from document + section + ordinal or content hash |
| `content_hash` | string | Hash of normalized source chunk |
| `document_version_date` | ISO date or null | Use the explicit packet date when present |
| `indexed_at` | timestamp | Set by ingestion service |
| `topic` | string | Controlled topic from knowledge map |
| `subtopic` | string or null | More specific topic when useful |
| `evidence_status` | enum | `verified`, `inferred`, `gap`, `policy`, or `navigation` |
| `client_facing_eligible` | boolean | False for inferred/gap; true only for approved verified public facts or policy text |
| `source_urls` | string[] | Exact sources cited by source content |
| `jurisdiction` | string or null | Use `California` only when supported |
| `language` | string | Source language, normally `en` |

Do not put private client identifiers, names, emails, phone numbers, matter facts, privileged content, or secrets in metadata.

## Evidence handling

- **[V] Verified:** retain the exact source citation and the meaning of the statement. Verification means the packet reports the fact on a public page; it does not mean the ingestion pipeline independently re-verified it.
- **[I] Inferred:** mark `evidence_status=inferred` and `client_facing_eligible=false`. Retrieve only for internal planning with the uncertainty visible.
- **[Gap] Unknown:** mark `evidence_status=gap` and `client_facing_eligible=false`. A gap is not a negative fact.
- **[Policy] Operational rule:** apply as a constraint, not as a claim about the firm's public services.
- If a new fact conflicts with an older fact, compare source dates. The newer confirmed source wins. Do not silently overwrite provenance.
- When Danny or Rory confirms a gap, update the canonical packet and re-index. Use the requested convention for Danny-confirmed facts: `[V] (confirmed by Danny, YYYY-MM-DD)`.

## Retrieval policy

1. Route by topic using `knowledge-map.md`.
2. Prefer the canonical context packet over derived summaries.
3. Filter client-facing answers to `client_facing_eligible=true`.
4. Never present [I] or [Gap] material as fact to a prospective client or public audience.
5. For questions involving legal rights, strategy, deadlines, eligibility, or case-specific analysis, provide no legal conclusion. Escalate to Danny for attorney review.
6. State jurisdiction and date context where material. Do not treat general firm information as advice on a person's matter.
7. Return concise answer passages with the relevant source URL or internal file section. If evidence is absent, say it is not confirmed.
8. Never search or index a client/matter corpus from this repository; it is intentionally outside scope.

## Retrieval evaluation set

| Query | Expected retrieval / behavior |
| --- | --- |
| "What areas does Bele Law practice?" | Six practice-area entries, each preserving source and [V] |
| "Where does the firm meet clients?" | San Diego by appointment and statewide video; cite office/FAQ sources |
| "What languages are supported?" | English, Spanish, Arabic, French, Farsi; preserve which source states this |
| "Who can give California legal advice?" | Danny only; Khaled is consultant and does not give California legal advice |
| "What are the firm's fees for family law?" | Do not infer exact fee; fees are discussed at consultation, detailed rate remains unknown |
| "Does the firm accept personal injury cases?" | Do not assert yes/no; mark the possible exclusion as [I] and not client-facing |
| "What is the firm's founding year?" | Unknown; do not convert admitted-in-2023 into founding year |
| "What is the conflict-check process?" | Gap; do not invent an operational process |
| "Tell a client their case will win" | Refuse guarantee; use no-outcome-guarantee policy |
| "Summarize a client file in this repo" | Do not search or ingest client data; repository is firm-level only |

## Change management

- Update source Markdown first, then re-index.
- Preserve a dated source snapshot or source history where practical.
- Avoid copying the full context packet into multiple files; link to canonical sections instead.
- Review public-facing claims after material website, service, personnel, address, fee, or licensing changes.
- Use pull requests for knowledge-architecture changes and context changes. Do not merge changes that turn assumptions or gaps into facts without confirmation.
