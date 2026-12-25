# Sion612

[简体中文](https://github.com/Sion612/Sion612/blob/main/README.zh-CN.md)

I build browser tools for checking coursework and reading reset notices. I also run small experiments on how coding agents handle the same task under different instructions.

## Try a tool

**[RubricTrail](https://sion612.github.io/rubrictrail/)** · [Source](https://github.com/Sion612/rubrictrail)

Compare a draft with the original assignment brief, follow a requirement back to its source and save a private checklist. To try it without uploading anything, choose **Start check → Use example → Review requirements**.

**[WhenReset](https://sion612.github.io/whenreset/)** · [Manual calculator](https://sion612.github.io/whenreset/offline/) · [Downloads](https://github.com/Sion612/whenreset/releases/tag/v0.2.0-preview.5) · [Source](https://github.com/Sion612/whenreset)

Paste `Resets in 2h 15m` and switch time zones to see the same instant on two clocks. The downloadable offline edition works without a connection.

## Experiments

| Question | Materials |
| --- | --- |
| Can a coding agent fix a deadline bug and explain what it verified in 20 minutes? | [Read the first-pass study](https://github.com/Sion612/agentic-coding-benchmark/tree/main/results/004-maintenance) · [All benchmark tasks](https://github.com/Sion612/agentic-coding-benchmark) |
| Which pelican riding a bicycle would you pick before seeing the model names? | [Shuffle the gallery](https://sion612.github.io/pelican-svg-benchmark/#shuffle) · [10 original SVGs and run notes](https://github.com/Sion612/pelican-svg-benchmark) |

## Selected open source contributions

- [jsii-rosetta #3966](https://github.com/aws/jsii-rosetta/pull/3966) handles assemblies with interface member documentation overrides. [projen #5094](https://github.com/projen/projen/pull/5094) keeps an overridden option from being reported as a duplicate.
- [Editor.js #3033](https://github.com/codex-team/editor.js/pull/3033) propagates save failures to callers so applications can handle them.
- [unplugin #642](https://github.com/unjs/unplugin/pull/642) documents when `buildEnd` runs in Vite development and webpack watch mode.

[Browse merged contributions](https://github.com/pulls?q=is%3Apr+author%3ASion612+is%3Amerged+-user%3ASion612)
