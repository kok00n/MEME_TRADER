# MEME_TRADER

Projekt: model / bot do tradingu meme coinów (głównie Solana).

Stan: **etap researchu edge'u** — przed projektowaniem MVP.

## Zawartość

- [`research/edge_research_v1.md`](research/edge_research_v1.md) — mapa edge'u z 10 obszarami (smart money, social, microstructure, quant filters, rug detection, stack technologiczny), 4 archetypy modelu, 5 otwartych pytań scopingowych. Stan: 2026-05-15, źródła 2025–2026.
- [`compass_artifact_wf-708f9786-2c7a-4947-9d1c-5c702fe9b980_text_markdown.md`](compass_artifact_wf-708f9786-2c7a-4947-9d1c-5c702fe9b980_text_markdown.md) — równoległy research z perspektywy quantowej (cross-sectional momentum, Kelly sizing, arXiv papers o pump.fun graduation models).

## Następne kroki

1. Wybrać 1–2 archetypy z `research/edge_research_v1.md` §10 jako kierunek MVP.
2. Określić budżet infra (RPC, data API), bankroll, język, poziom autonomii.
3. Zaprojektować architekturę komponentów dla wybranego archetypu.

## Konwencje

- **NIE commituj** plików z private keys, .env, wallet keypairs — `.gitignore` to wyłapuje, ale waliduj `git status` przed każdym commitem.
- Research i kod trzymamy osobno (`research/` vs przyszłe `src/`).
