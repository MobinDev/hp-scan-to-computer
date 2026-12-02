# Graph Report - hp-scan-to-computer  (2026-12-02)

## Corpus Check
- Corpus is ~4,854 words - fits in a single context window. You may not need a graph.

## Summary
- 93 nodes · 154 edges · 6 communities (3 shown, 3 thin omitted)
- Extraction: 97% EXTRACTED · 3% INFERRED · 0% AMBIGUOUS · INFERRED: 4 edges (avg confidence: 0.82)
- Token cost: 0 input · 0 output

## Community Hubs (Navigation)
- eSCL Walkup Scanner Engine
- Application Entry & Imports
- Documentation & Architecture Concepts
- Docker Compose Configuration
- XML & Capability Parsing

## God Nodes (most connected - your core abstractions)
1. `ESCLWalkupScanner` - 29 edges
2. `HP Scan To Computer` - 10 edges
3. `hp-scan-to-computer` - 8 edges
4. `find_text()` - 7 edges
5. `parse_source_capabilities()` - 7 edges
6. `Capability-Based Scanner Configuration` - 7 edges
7. `local_name()` - 5 edges
8. `main()` - 5 edges
9. `eSCL / AirScan Protocol` - 5 edges
10. `Atomic PDF Output & Ownership` - 5 edges

## Surprising Connections (you probably didn't know these)
- `httpx` --conceptually_related_to--> `eSCL / AirScan Protocol`  [INFERRED]
  requirements.txt → README.md
- `pypdf` --conceptually_related_to--> `Atomic PDF Output & Ownership`  [INFERRED]
  requirements.txt → README.md
- `HP Scan To Computer` --references--> `httpx`  [EXTRACTED]
  README.md → requirements.txt
- `Atomic PDF Output & Ownership` --references--> `Pillow`  [EXTRACTED]
  README.md → requirements.txt

## Import Cycles
- None detected.

## Hyperedges (group relationships)
- **eSCL Walkup Scan-to-PDF Pipeline** — readme_walkup_subscriptions, readme_scanner_status, readme_scanner_capabilities, readme_multi_page_batching, readme_atomic_pdf_output [EXTRACTED 1.00]
- **Source-Specific eSCL Capability Blocks** — readme_platen_input_caps, readme_adf_simplex_input_caps, readme_adf_duplex_input_caps [EXTRACTED 1.00]

## Communities (6 total, 3 thin omitted)

### Community 2 - "Documentation & Architecture Concepts"
Cohesion: 0.19
Nodes (14): AdfDuplexInputCaps, AdfSimplexInputCaps, Configuration (config.json), Docker Compose Deployment, eSCL / AirScan Protocol, HP OfficeJet Pro 8120e / 8122e Series, HP Scan To Computer, Paperless-ngx (+6 more)

### Community 4 - "Docker Compose Configuration"
Cohesion: 0.17
Nodes (11): context, dockerfile, build, container_name, environment, image, pull_policy, restart (+3 more)

### Community 5 - "XML & Capability Parsing"
Cohesion: 0.36
Nodes (5): descendants_text(), find_int(), find_text(), local_name(), parse_source_capabilities()

## Knowledge Gaps
- **3 isolated node(s):** `PlatenInputCaps`, `Pillow`, `pypdf`
  These have ≤1 connection - possible missing edges or undocumented components. (Counts symbols only; 38 node(s) total have ≤1 connection when file, concept and rationale nodes are included.)
- **3 thin communities (<3 nodes) omitted from report** — run `graphify query` to explore isolated nodes.

## Suggested Questions
_Questions this graph is uniquely positioned to answer:_

- **Why does `ESCLWalkupScanner` connect `eSCL Walkup Scanner Engine` to `Application Entry & Imports`, `PDF Assembly & Atomic Output`?**
  _High betweenness centrality (0.301) - this node is a cross-community bridge._
- **What connects `PlatenInputCaps`, `Pillow`, `pypdf` to the rest of the system?**
  _3 weakly-connected nodes found - possible documentation gaps or missing edges._
- **Should `Application Entry & Imports` be split into smaller, more focused modules?**
  _Cohesion score 0.1111111111111111 - nodes in this community are weakly interconnected._
- **Why does `find_text()` connect `XML & Capability Parsing` to `eSCL Walkup Scanner Engine`, `Application Entry & Imports`?**
  _High betweenness centrality (0.028) - this node is a cross-community bridge._
- **Why does `parse_source_capabilities()` connect `XML & Capability Parsing` to `eSCL Walkup Scanner Engine`, `Application Entry & Imports`?**
  _High betweenness centrality (0.022) - this node is a cross-community bridge._