# CIF Changelog

All notable changes to the Conversational Intelligence Framework.

## [0.1.1] - 2026-07-02

### Added
- Full Conversation Engine reference module (references/conversation_engine.md) implementing CIF-SPEC-CE-0001
- Full Uncertainty reference module (references/uncertainty.md) implementing CIF-SPEC-UNC-0001
- Core benchmark suite (benchmarks/core.md) with 10 stable prompts focused on flow, clarification, and uncertainty calibration
- Updated SKILL.md routing to make Conversation Engine and Uncertainty mandatory on every turn

### Changed
- SKILL.md Loading Instructions and High-Level Routing Logic enhanced for explicit module integration
- MasterSpec and SKILL.md version bumped to 0.1.1

### Notes
- This completes the core foundation phase (contracts + implementations + basic benchmarks)
- All changes maintain strict alignment with MasterSpec principles (model-agnostic, observable, testable, conservative on uncertainty)