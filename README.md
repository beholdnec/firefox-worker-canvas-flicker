# Firefox: two problems with animations drawn by a worker

1. [The canvas flickers while the page changes](#1-worker-drawn-webgpu-canvas-flickers-while-the-page-changes)
2. [The worker stops about every 5 seconds](#2-the-worker-stops-about-every-5-seconds)

## 1. Worker-drawn WebGPU canvas flickers while the page changes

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

## 2. The worker stops about every 5 seconds

Demo: https://beholdnec.github.io/firefox-worker-canvas-flicker/worker-idle-gc.html

A bar moves across a canvas, drawn by a worker or by the page (the first
setting). Below it is a list of every gap between two frames of more than 30 ms.

- **Expected:** no long gap every 5 seconds, in the worker as in the page.
- **Seen:** in headless Firefox 162 on Windows 11, a gap of about 150 ms every
  5.2 seconds in the worker, and none in the page.

This matches [Mozilla bug 2085702](https://bugzilla.mozilla.org/show_bug.cgi?id=2085702):
a garbage collection meant for idle workers also runs in busy ones.

The settings can be given in the address: `?where=worker|page`,
`?objects=0..4000000` (objects held; more make the gaps longer).

Everything is in `worker-idle-gc.html`; there are no dependencies.
