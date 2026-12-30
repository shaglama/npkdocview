# npkdocview

A document viewer for the [npkgui](https://github.com/shaglama/npkgui) stack, in [Nitpick](https://github.com/alternative-intelligence-cp/nitpick), without C libraries. It will show technical documents without a browser: Markdown, formulas, diagrams and charts as native widgets.

**Planned.** Nothing here can be used yet. The [execution order](https://github.com/shaglama/npkgui/blob/main/roadmap/EXECUTION-ORDER.md) shows what comes before it.

## What it will do

- CommonMark and GitHub-flavoured Markdown in linear time, with highlighted code.
- Formulas set with the OpenType MATH table.
- Diagrams and charts, drawn as vectors.
- No scripts, no network, and limits for everything that a document can ask for.

It draws through [npkgui](https://github.com/shaglama/npkgui), with text from [npktext-shape](https://github.com/shaglama/npktext-shape) and pictures from [npkimg](https://github.com/shaglama/npkimg) and [npksvg](https://github.com/shaglama/npksvg). [npkforge](https://github.com/shaglama/npkforge) shows documentation with it.

## What's here

| | |
|---|---|
| [Blueprint](research/NPKDOCVIEW-MASTER-BLUEPRINT.md) | The design, the interfaces that others rely on, the work packages and their acceptance tests |
| [Phase 0](roadmap/PHASE0-CHECKLIST.md) | Where to begin |
| `src/seed` | Small programs that pin down the riskiest arithmetic of the plan |

`scripts/verify_seed.sh` builds the seed with `npkc`, runs it at `-O0` and `-O2`, and has NIKOS check it where that is installed. It
needs Linux on x86-64 and LLVM 20.1.8.

## License

Apache-2.0. See [LICENSE](LICENSE).
