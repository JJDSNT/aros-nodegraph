# Rendering

Baseline Graphics.library/RastPort backend; optional enhanced Cairo backend after feasibility. Same graph geometry and hit testing across both. Prefer native screen pens, theme integration, font metrics, clipping and bounded dirty-region redraw. Classic profile must not require truecolor, Cairo or a full-size ARGB framebuffer. Enhanced profile may offer antialiasing, Bezier curves and rounded nodes.

Investigate current Cairo port, pixel formats, stride, alpha, surface lifetime, transfer cost and native SDK availability. Historical AROS Cairo ports are leads, not verified current dependencies. Measure redraw latency, memory, stack and binary size on hosted x86_64 and emulated m68k. Compare full redraw with damage-based rendering. Avoid assumptions about acceleration or screen depth.
