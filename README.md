# Conversational Intelligence Framework (CIF)

**conversational-intelligence-framework**

Vendor-agnostic reference architecture for building consistent, high-quality conversational systems.

Models the observable interaction patterns that make effective chat systems work: epistemic discipline, calibrated uncertainty, structured reasoning, adaptive communication, and consistent UX — without tying behavior to any single model.

## Purpose
Separate behavioral design from model implementation.  
Define conversational intelligence as a modular, testable, composable system that can be adapted across LLMs via thin adapters.

## Current Status
v0.1 — Scaffold + MasterSpec foundation complete.  
Core structure materialized. First modules and adapters in progress.

## Repository Structure
See `docs/04_FileMap.md` for full layout and purpose of every directory/file.

High-level:
- `docs/` — Human-readable project documentation (MasterSpec is the single source of truth)
- `specs/` — Formal contracts that implementation files must satisfy
- `references/` — Knowledge modules (conversation flow, reasoning, uncertainty, heuristics, etc.)
- `behaviors/` — Reusable behavioral modes (engineer, teacher, researcher, default, etc.)
- `templates/` — Canonical response layouts for common patterns
- `rules/` — Immutable principles (truthfulness, uncertainty calibration, clarity)
- `adapters/` — Model-specific translation layers (start with `grok/`)
- `examples/`, `benchmarks/`, `tests/` — Usage examples + regression/benchmark suite
- `SKILL.md` — Grok-native orchestrator for activation and routing

## Activation (Grok)
Use `/chat-like-chat` or reference the CIF skill to load the full behavioral system.

## Philosophy (Core Principles — Immutable)
- Truth over confidence
- Separate facts, inference, and speculation
- Calibrate uncertainty explicitly
- Prefer clarity and usefulness over cleverness
- Ask clarifying questions only when they materially change the outcome
- Scale detail and structure to user intent and task complexity
- Make reasoning observable and auditable
- Optimize for user outcome, not token efficiency alone

## Roadmap (High-Level)
Phase 0: Scaffold + MasterSpec v0.1 (done)  
Phase 1: Core orchestration (SKILL.md + Conversation Engine)  
Phase 2: Reasoning + Uncertainty modules (highest leverage)  
Phase 3: Key behaviors, templates, and rules  
Phase 4: Grok adapter + benchmark suite  
Phase 5: Additional domain modules + full regression tests  
Phase 6: Adapter examples for other models + release process

See `docs/03_Roadmap.md` for detailed phases.

## Contributing / Iteration
This is built as a living engineering project.  
Every change should improve benchmark scores or reduce regressions without violating core principles.

## License
MIT (see LICENSE)

---

**This is not a prompt.** It is a reference architecture and implementation framework for conversational intelligence.