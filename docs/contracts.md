# Interaction and API

Proposed capabilities: add/remove nodes and ports, connect/disconnect, select, move, pan, zoom, fit, read-only mode, hit testing, grid, keyboard navigation, group and minimap. Support directed edges, port labels and type metadata; application validates semantic compatibility. No workflow execution in the class.

Illustrative methods: MUIM_NodeGraph_AddNode, RemoveNode, AddPort, Connect, Disconnect, FitView, Clear. Illustrative attributes: MUIA_NodeGraph_Zoom, ReadOnly, ShowGrid, SelectedNode. These are not assigned IDs or ABI commitments. Investigate namespace allocation and external MCC packaging.

Notifications distinguish proposed edits from committed changes. Define reentrancy, callback lifetime, ownership, stable identifiers, allocation failure rollback, deletion of incident edges, undo/redo ownership and GUI-task affinity. Avoid borrowed pointers surviving mutation. Bound text lengths, coordinates, graph sizes and redraw work. Test cancellation of drags on hide, cleanup and focus loss.
