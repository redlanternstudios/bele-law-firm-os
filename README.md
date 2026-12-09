# Bele Law Firm OS

The operating system for Bele Law, P.C., a California law firm based in San Diego.

## Start here

- [Firm context packet](context/bele-law-context-packet.md) — canonical firm facts and explicit evidence tags.
- [RAG ingestion guide](knowledge/README.md) — chunking, metadata, retrieval, and update rules.
- [Knowledge map](knowledge/knowledge-map.md) — domain taxonomy and retrieval routing.
- [Assistant operating rules](knowledge/assistant-operating-rules.md) — legal, privacy, and communication guardrails.

## Non-negotiable safeguards

- Do not add client names, matter details, confidential documents, API keys, passwords, or other secrets to this repository.
- Keep credentials in environment variables or a local git-ignored `.env`.
- Never promise legal outcomes or give legal advice in the firm's name. Danny Sawaf is the only California-licensed attorney identified in the firm context and is the only person who gives California legal advice.
- Treat [I] as an assumption and [Gap] as unknown. Do not use either in client-facing content without confirmation from Danny.
- Keep public-facing Bele Law materials distinct from other brands and organizations.

This repository contains firm-level operational knowledge, not a client or matter database.
