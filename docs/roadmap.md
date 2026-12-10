# Proposed roadmap

| Gate | Delivery | Acceptance |
|---|---|---|
| NG0 | Research and feasibility | Pinned source audit; native custom Area drawing and input POC; owner review |
| NG1 | Generic graph core | Host tests for IDs, mutation, cycles, edge cleanup and allocation failure |
| NG2 | Basic native rendering | Nodes, labels, ports and edges; clipping and screen lifecycle |
| NG3 | Interaction | Move, select, focus, drag cancellation and notifications |
| NG4 | Interactive connections | Port hit tests, rejection, deletion and rollback |
| NG5 | Viewport | Pan, zoom, fit and coordinate round-trip tests |
| NG6 | Optional Cairo | Equivalent geometry; measured memory and latency; baseline still works |
| NG7 | Advanced editor features | Minimap, grouping, themes and undo contract |
| NG8 | External MCC and SDK | Load/unload, headers, demo, docs, clean SDK build |
| NG9 | Flow Studio integration | Public API only; graph round-trip and domain validation |
| NG10 | Platform qualification | Hosted x86_64, m68k and other targets as available; measured limits |

POC-01 draw nodes; POC-02 drag and update edges; POC-03 pan/zoom/select; POC-04 compare renderers; POC-05 measure x86_64/m68k. Run minimal m68k checks early rather than defer all portability to NG10. Sequence is proposed; no implementation authorized by this document.
