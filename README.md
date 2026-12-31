# Firefox: worker-drawn WebGPU canvas flickers while the page changes

Demo: https://beholdnec.github.io/firefox-worker-canvas-flicker/

A worker draws a moving picture with WebGPU into the page's canvas
(`transferControlToOffscreen`). Over the canvas, the page has a text that
changes with every frame drawn.

- **Expected:** the stripes and the large number only move forward, and do not flicker.
- **Seen:** they flicker in Firefox 162 on Windows 11 (144 Hz display).

Clear the first checkbox to stop the page's text changing, and compare.

The pattern matches [Mozilla bug 2091844](https://bugzilla.mozilla.org/show_bug.cgi?id=2091844),
which was reported on macOS.

The settings can be given in the address: `?change=0|1`, `?load=0..100` (GPU
work), `?rate=30|60|0` (frames a second; 0: every screen refresh).

Everything is in `index.html`; there are no dependencies.
