# Early Effect

## [Histos 0.7.3](https://github.com/early-effect/histos) — three clients, one graph

Histos is an effect-oriented Scala build tool: a Scala program defines the graph, and ZIO effects do the work. The CLI, the Metals editor integration, and agents using Model Context Protocol (MCP) work from the same build graph.

[Histos docs](https://www.earlyeffect.rocks/histos/) · [MCP setup](https://www.earlyeffect.rocks/histos/mcp.html)

## [Terret](https://github.com/early-effect/terret) — typed Scala code mode for coding harnesses

Terret connects MCP hosts to Grok Build and dsh. Its typed Scala jobs expose input and result schemas over MCP. On macOS, a Seatbelt sandbox confines the shell commands Terret launches for Grok ACP sessions. With MCP step-up enabled, you can review a pending call in `/watch` and approve that one call with Touch ID on a supported Mac.

[Terret docs](https://www.earlyeffect.rocks/terret/) · [Jobs](https://www.earlyeffect.rocks/terret/jobs.html) · [Sandbox](https://www.earlyeffect.rocks/terret/security.html) · [Watch approvals](https://www.earlyeffect.rocks/terret/watch.html)

## Libraries and tools

| Project | What it does |
| --- | --- |
| [ascent](https://github.com/early-effect/ascent) | Reactive UI for Scala 3 and ZIO, with direct DOM rendering and resource-safe lifecycles. |
| [chekhov](https://github.com/early-effect/chekhov) | ZIO-first Playwright client and Scala.js browser testing toolkit. |
| [conduit](https://github.com/early-effect/conduit) | Unidirectional state management with ZIO. |
| [dsh-heddle-apps](https://github.com/early-effect/dsh-heddle-apps) | A dsh plugin that hosts MCP Apps. |
| [groks-beard](https://github.com/early-effect/groks-beard) | Effect-first VS Code and Cursor client for Grok Build. |
| [hall-monitor](https://github.com/early-effect/hall-monitor) | Applies rules to model calls and presents a provider interface to the harness. |
| [heddle](https://github.com/early-effect/heddle) | An effectful capability service for HTTP and MCP. |
| [hexis](https://github.com/early-effect/hexis) | ZIO and Scala 3 SDK for TypeSafe System One (Jev). |
| [marklit](https://github.com/early-effect/marklit) | Compiles and runs Scala 2.13 and Scala 3 code blocks in the same Markdown file. |
| [mechanoid](https://github.com/early-effect/mechanoid) | Type-safe, effect-oriented finite state machines for Scala 3 and ZIO. |
| [mermoid](https://github.com/early-effect/mermoid) | Mermaid-compatible diagram-to-SVG renderer for Scala 3, styled with CSS. |
| [preactile](https://github.com/early-effect/preactile) | A Scala.js UI library built on Preact. |
| [saferis](https://github.com/early-effect/saferis) | Type-safe SQL client and interpolator for Scala 3 and ZIO. |
| [sbt-dynver-ci](https://github.com/early-effect/sbt-dynver-ci) | Cache-friendly sbt-dynver policy with stable jar names between tags. |
| [sbt-splice](https://github.com/early-effect/sbt-splice) | sbt 2 plugin that splices pinned JavaScript into Scala.js linker output without Node. |
| [slayer](https://github.com/early-effect/slayer) | ZIO service stubbing for Scala 3, including generic methods and multiple parameter lists. |
| [specular](https://github.com/early-effect/specular) | Scala tests-as-docs site generator: DocSpecs assert in CI and render through Ascent. |
| [zipx](https://github.com/early-effect/zipx) | sbt 2 plugin that generates GitHub Actions CI from the build definition. |

## Demos, benchmarks, and infrastructure

- [histos-bench](https://github.com/early-effect/histos-bench) builds the same graph with Histos and with sbt 2 and zipx.
- [todo-mcp-demo](https://github.com/early-effect/todo-mcp-demo) is a heddle MCP App with a todo board, a browser page, and a dsh host.
- [zipx-ci-lab](https://github.com/early-effect/zipx-ci-lab) exercises zipx CI features such as affected-project gating and cache reuse.
- [early-effect.github.io](https://github.com/early-effect/early-effect.github.io) powers the [Early Effect project hub](https://www.earlyeffect.rocks/).
- [.github](https://github.com/early-effect/.github) houses the organization's reusable GitHub Actions workflows.
