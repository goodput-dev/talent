---
github: EwertonLealBR
name: Ewerton Leal
headline: Offline regression tests for streaming APIs and AI agents
availability: not-looking
open_to: collaboration
work_mode: remote
location: Brazil
areas: UTF-8, Server-Sent Events, tool calling, Python, Node.js
links: https://ewertonleal.com.br/
---

## What I can do for you

I help maintainers reproduce bugs that only show up when a stream breaks at the wrong byte or two tool calls finish out of order. I build small tests with synthetic inputs so teams can replay the failure in CI without a model account or customer data.

## Proof of work

- [Goodput #29](https://github.com/goodput-dev/goodput/pull/29) fixed a streaming bug that could corrupt a character when its UTF-8 bytes arrived in separate reads.
- I maintain [sse-shatter](https://github.com/EwertonLealBR/sse-shatter) to replay different ways of splitting the same stream and toolturn-check to check tool calls against their results.

## How to reach me

For a public bug report, open an issue in the relevant repository with a small synthetic example. I work in Portuguese and English.
