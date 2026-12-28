# Grainline

Fit a cut list around defects in a leftover sheet and check each placement before marking the material.

[Open Grainline](https://winterlabs.srv1165436.hstgr.cloud/grainline/) · [Watch the 64-second film](https://winterlabs.srv1165436.hstgr.cloud/grainline/watch.html) · [Read the project notes](projects/grainline/README.md)

[![Grainline film poster](projects/grainline/poster.jpg)](https://winterlabs.srv1165436.hstgr.cloud/grainline/watch.html)

Built for [NXT-G3N:NOW](https://luma.com/hbugupos). OpenAI Codex developed the project and tests at Ayush Ojha’s request. See the [full credits and limitations](projects/grainline/README.md) for the methods, data and tools used.

## Run locally

Use Node.js 22 or newer and Python 3.12 from the repository root. The browser build uses Node's built-in modules.

```sh
npm test
npm run build
npm start
```

Open [the local app](http://127.0.0.1:8090/grainline/). The server binds to loopback. The film streams from Winter Labs.

## Browser checks

In a Python virtual environment, run these commands after the build. The test starts its own server for desktop and mobile checks.

```sh
python -m pip install -r test/requirements.txt
python -m playwright install chromium
python test/flows.py grainline
```

To test the hosted app and film playback, run `python test/flows.py grainline --url https://winterlabs.srv1165436.hstgr.cloud --video`.

## Source and film

The [application source](projects/grainline/) matches the [deployed project snapshot](https://github.com/ayushozha/winter-labs-2026/tree/316669e112c658cf459fb9ca6b36b2ff7d0d93c1/projects/grainline/) byte for byte. The per-project build and test runner are adapted for this repository.

The [Motion Studio composition](https://github.com/ayushozha/winter-labs-2026/tree/316669e112c658cf459fb9ca6b36b2ff7d0d93c1/motion/grainline) includes the creative brief and render checks. [Download the MP4](https://winterlabs.srv1165436.hstgr.cloud/films/grainline.mp4) or read the [captions](projects/grainline/captions.vtt). The film’s SHA-256 digest is `df1b6267587bf6ca8b5e944a7325e5e0449ada90f380e67288ede3d8085f3d68`.
