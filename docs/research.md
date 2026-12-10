# Research and evidence

Confirmed: upstream Graph.mcc is a subclass of Area.mui for sampled value series, not relational graph editing. Its documented API includes EntryCount, PeriodCeiling, ValueCeiling, GetSourceHandle and Timer. See https://github.com/aros-development-team/AROS/commit/af7c436f49a6f1294e6e5538514a6e09418b8cbd . The subsequent stabilization commit https://github.com/aros-development-team/AROS/commit/c2f3892b5797dfea14103bceffba4e96bd4f1fde describes source handles, reset, aggregation and resource ownership; full implementation audit pending.

Nuklear is an ANSI C immediate-mode toolkit with separate rendering/input backends, MIT or public-domain licensing: https://github.com/Immediate-Mode-UI/Nuklear . Its node editor demo is a research candidate, not imported code. Compare interaction and geometry algorithms with retained-mode Zune. Other candidates: https://github.com/Nelarius/imnodes and https://github.com/Fattorino/ImNodeFlow (C++/Dear ImGui references, not dependencies).

NG0 must inspect current upstream MCC build and lifecycle, exact Cairo availability, node-editor source and license provenance, existing equivalent classes, and SDK/architecture constraints. Pin source revisions and record negative findings without claiming exhaustive absence. No third-party code copied yet.
