# Copilot Prompts

> Instructions, prompts, "skills" and agents for Gen AI, especially GitHub Copilot.

VsCode supports **agent orchestration** in the main version (not the insider) since January 2026 (see its [release note](https://code.visualstudio.com/updates/v1_109#_agent-orchestration)).

I'm testing [Copilot Orchestra](https://github.com/ShepAlderson/copilot-orchestra) to work in TDD, with some customizations:

- Models: the review is made using *GPT-5.2-Codex* while other tasks are tackled by Claude models, Haiku for the implementation, Sonnet for the rest, and we still have the possibility to override this default and use let the Conductor use Opus for instance.
- TDD: using a variant I called TDD²
- Markdown lint
- [Commitji](https://github.com/rdeneau/commitji) git commit style
- F# skills for the implementer.
