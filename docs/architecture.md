# Architecture

Proposed retained-mode component derived from Area.mui. Separate graph model (nodes, ports, edges, stable IDs), geometry and viewport, interaction state, renderer and Zune adapter. Core must be host-testable and independent of Zune where practical. Use C as initial candidate. No mandatory Cairo, OpenGL, AI, network or workflow dependency.

Applications own domain semantics and execution; the class owns presentation state and a bounded visual graph representation. Establish explicit copy/borrow contracts and transactional edits. Cyclic graphs are permitted in the visual model; applications may reject connections according to domain rules.

Flow Studio is a candidate consumer, alongside Cine Toaster and audio/MIDI routing. Optional future BOOPSI adapter is not a first-release requirement. Graph.mcc remains a separate time-series component potentially useful for telemetry.
