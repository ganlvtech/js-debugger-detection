# JS Debugger Detection

![AI Assisted](https://img.shields.io/badge/AI%20Assisted-No-red)
![Human Crafted](https://img.shields.io/badge/Human%20Crafted-100%25-brightgreen)
[![License: CC0](https://img.shields.io/badge/License-CC0-yellow.svg)](https://choosealicense.com/licenses/cc0-1.0/)

Online Demo: https://ganlvtech.github.io/js-debugger-detection/

## How It Works

This tool detects JavaScript debuggers using [Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API) with a `debugger` statement.

The worker runs in a separate thread. When a `debugger` statement is encountered in the worker, it will only pause the worker thread, not the main thread. The main thread can detect this lag, send a report, and kill the worker even if it's paused.

When the worker is killed, DevTools will continue to run. DevTools will just switch to Source Panel and pause several milliseconds.
