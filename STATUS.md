# SigmaOS-craft-libs — Status, Connections & AI Agent Development Rules

> **Last Inspected:** 2026-12-08 | **Component ID:** `sigmaos-craft-libs` | **License:** `GPL-3.0-or-later`

## 1. Current Working Status

- **Description:** > CraftLibs — Shared Libraries — Creative application module in the 20-module Craft Suite. Part of the SigmaOS ecosystem.
- **Working State:** **Implemented & Tested**
- **Component Metadata:** Name `SigmaOS-craft-libs` · Version `0.1.0` · Kind `creative_suite` · Category `Office`
- **Declared Maturity:** `Implemented` | **Active Registry (`COMPONENTS-ACTIVE.toml`):** No
- **Test Evidence:** Compiles
- **Next Milestone:** Verification test suite
- **Primary Language & Build:** `Rust` (`Cargo.toml`)
- **Codebase Footprint:** 2 source file(s), 217 non-empty LOC, 0 dedicated test file(s), Unit/Inline Tests: Yes
- **Rust Safety Guard:** Missing `#![forbid(unsafe_code)]`
- **CI Workflows:** `ci.yml`
- **Git State:** Branch `main` · Remote `https://github.com/AaryanSinghChauhan09/SigmaOS-craft-libs.git` · Last Commit: `5cb07e3 (2026-12-08) consolidation: repoint alias chain to final canonical SigmaOS-craft-core` · Dirty Paths: 2

## 2. Connection Status (SigmaOS Fleet Interconnectivity)

- **Provides:** `color-management`, `font-loader`, `codecs`
- **Consolidation / Suite Status:** Consolidated into suite `craft` (`SigmaOS-craft-core`)
- **Fleet Control Plane (`SigmaOS`):** `tools-sigmaos.sh` Present · `AGENTS.md` Present · `COMPONENTS.toml` Registered
- **GitHub Wiki Staging (`wiki/`):** Present (WARNING: contains unreplaced `$comp` placeholder)
- **Reverse Dependents (0):** None
- **Declared Dependencies (0, 0 unresolved):**
- None declared (`depends_on = []`).

## 3. AI Agent Rules for Future Development

### 3.1 Core SigmaOS Engineering Rules (Mandatory)

- **No Demo & No Stub:** Every scaffold or placeholder must be upgraded to real, tested, production-ready code. Never leave `todo!()`, `unimplemented!()`, or dummy outputs.
- **SigmaOS Identity Only:** Shipped code, comments, UI strings, and docs must carry SigmaOS identity only — never reference upstream/external project names in shipped code or UI.
- **Verification Gate:** Before marking any change done:
  - Enforce `#![forbid(unsafe_code)]` in crate root (`src/lib.rs` / `src/main.rs`).
  - Run `cargo fmt --all -- --check`, `cargo clippy --all-targets --all-features -- -D warnings`, `cargo build`, and `cargo test`.
- **Testing Standard (AAA + FIRST):** Write Fast, Isolated, Repeatable, Self-Validating, Timely tests using Arrange-Act-Assert, including deterministic failure-path tests.
- **Security & Git Hygiene:** Single `main` branch (feature branches only for tested work, merged after tests pass). Never commit secrets/keys/tokens; use env vars or SigmaOS secret manager. Maintain `GPL-3.0-or-later` licensing and SOLID/DRY/KISS/YAGNI principles.
- **Registry Sync:** Keep `COMPONENT.toml` truthful and run `make verify` in `SigmaOS` when changing `[contract]` `provides` or `depends_on`.

### 3.2 Domain-Specific Rules (Office Suite, Documents, Spreadsheets & Publishing)

Architectural and reliability patterns inspired by mature open-source components in this domain:

- **Comparable Open-Source Inspirations:** LibreOffice & ONLYOFFICE (ODF/OOXML document models); Typst & Pandoc (incremental layout & AST format conversion); Thunderbird / CalDAV-IMAP (local-first mail & calendar sync).

- Keep the document AST/model strictly decoupled from rendering and export backends (PDF/HTML/ODF/OOXML).
- Follow SigmaOS offline-first, zero-CDN web/app standards: bundle all fonts, icons, and scripts locally.
- Maintain deterministic round-trip import/export tests so formatting and formulas never silently drop data.
- Protect against zip-bombs, XXE, and malformed embedded macros when parsing external documents.

## 4. Future Development Plan (Open-Source Inspired Roadmap)

### 4.1 Immediate Actions (Stabilize & Verify)

- [ ] Add `#![forbid(unsafe_code)]` to the crate root and verify `cargo clippy -- -D warnings` passes.
- [ ] Replace `$comp` template placeholders in `wiki/` and sync to the SigmaOS GitHub Wiki.
- [ ] Deliver declared next milestone: Verification test suite.

### 4.2 Architecture & Feature Roadmap (Office Suite, Documents, Spreadsheets & Publishing)

1. Decouple canonical document AST from ODF/OOXML/PDF/Markdown renderers with round-trip fidelity tests (Typst/Pandoc pattern).
2. Ensure 100% offline-first local asset bundling (zero CDN) and sandboxed parsing for untrusted documents.
3. Integrate unified suite IPC with `SigmaOS-office` for seamless cross-app linking.

<!-- sigmaos-whats-next:begin -->

## What's next

- **Declared maturity:** `Implemented`
- **Next milestone:** Verification test suite
- **Test evidence:** Compiles
- Declared next milestone: Verification test suite
- Harden edge cases, extend differential tests against the reference behavior, and wire the component into the ISO image / dependent suites.
- Agent entry points: `AGENTS.md` (rules), `STATUS.md` (current state + fleet connections), `COMPONENT.toml` (contract), `wiki/` (full docs).

<!-- sigmaos-whats-next:end -->
