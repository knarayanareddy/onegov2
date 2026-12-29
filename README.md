# onegov2 — Drinkwaterzekerheid Scenario Engine (design only)

Design and specification repository for the OneGov #2 hackathon entry
(GovTechNL, 4–5 June 2026, The Hague). The project is a replayable, citeable
scenario engine that extends the `onegov2-spatial-assistant` from "describe
what is" to "explore what could be" for drinking-water security in
Zuid-Holland in 2040.

## Status

**Design only.** This repository contains Markdown design documents and
patches. It has no application code, no build, no tests, and no CI. The
embedded README and `.env.example` in the main design document (end of
`onegov2_design_document_complete.md`) describe the target layout
(`src/backend`, `src/frontend`, `docs/`, `scripts/`, `docker-compose.yml`);
those paths do not exist here.

## Contents

| File | Purpose |
| --- | --- |
| `onegov2_design_document_complete.md` | Authoritative v2.0 implementation spec (6125 lines): scope, data model, LangGraph workflow, calculation engine, frontend components, state, error handling, traceability, build plan, plus an embedded target README and environment template. |
| `initdoc/onegov2designdocumentcompleteversion.md` | Earlier complete design version (5207 lines). |
| `initdoc/onegov2designdocument.md` | Earlier design document (1639 lines). |
| `initdoc/onegov2designdoccomplete.md` | Compact earlier complete design (943 lines). |
| `initdoc/onegov2designdocumentv1.md` | First design version (1408 lines). |
| `initdoc/stakeholdercritique.md` | Critique from five stakeholder viewpoints and consolidated gap list. |
| `initdoc/patches.md` | Patch: Kadaster GGC UX baseline and government app-shell conventions. |
| `initdoc/tooltips.md` | Patch: accessible Help System (registry, tooltips, popovers). |
| `initdoc/README.md` | Empty placeholder. |

## Target architecture

The design proposes:

- **Frontend:** Vue 3, Vite, Pinia, Leaflet; government map-viewer UX based on
  Kadaster GGC patterns and WCAG 2.1 AA.
- **Backend:** FastAPI, LangGraph workflow with one `/scenario/run` SSE
  endpoint, DuckDB scenario cache, GreenPT LLM, MLflow for run tracking.
- **Calculation engine:** demand, chloride, capacity, KRW, onset, stakeholder
  rules, interventions, and human-scale reference values.
- **Data sources:** PDOK/DSO (drinkwaterzekerheid, gebiedsviewer),
  WUR/PDOK LGN, CBS, KNMI'23, and the live Rijkswaterstaat Waterinfo API.
- **Reproducibility:** scenario hash (SHA-256), stable URL, citation block,
  dataset versions, git commit, fixed random seeds.

Golden paths: drop-a-pin datacenter scenario (Type 3) and intake-outage
scenario for the Hollandse IJssel (Type 1). Types 2 and 4 are stretch goals.

## Security, privacy, and governance notes

- The design explicitly excludes production SaaS features: authentication,
  multi-tenancy, and SLAs. Do not expose an implementation publicly without
  adding them.
- API keys (GreenPT, Waterinfo, PDOK if needed) belong in `.env` only. Do not
  commit `.env` or real keys. The template shows placeholder values.
- The Waterinfo chloride check is mandatory for IJssel, Lek, and Maas. The
  design requires an explicit warning and source label when cached or
  synthetic fallback values are used; never present them as live data.
- Outputs must carry source links, assumptions, and dataset versions to
  support auditability and Woo (open-government) requests.
- Limit CORS origins and bind local development services to loopback unless a
  deliberate deployment requires otherwise.

## Next steps

1. Build the backend skeleton and `scripts/blocking_checks.py` first, as
   described in the build plan in `onegov2_design_document_complete.md`.
2. Add `src/backend` and `src/frontend` from the target tree, plus
   `docker-compose.yml` and `.env.example`.
3. Add tests for both golden paths before expanding to stretch scenarios.
4. Add CI (lint, type check, unit tests) when real code exists.
5. Decide whether the older `initdoc/` drafts stay as an archive or move to a
   separate history branch.

## License

The target README states MIT, but this repository has no `LICENSE` file yet.
