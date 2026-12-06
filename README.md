# brand-bench

Nine coding agents, one Astro product-update prompt, and one design system ([hmziq brand kit](https://brand.hmziq.rs/)).

- **Live showcase:** https://brand-bench.hmziq.xyz/
- **Write-up:** https://blog.hmziq.rs/posts/nine-agents-one-brand-kit/

![Contact sheet of all nine desktop heroes](docs/screenshots/contact-sheet.webp)

## The prompt

Every model received the exact same prompt with its own output path under `apps/site/src/pages/` and no mention of linting, comments, or that it was a benchmark:

```text
Create a new page at apps/site/src/pages/<slug>.astro showcasing a product update
with a hero, a feature comparison grid, a pricing section, a code example, and an FAQ.
Do not spawn subagents and do not commit.
```

Each run had access to the same four-line `AGENTS.md`, including the barrel pointer to `packages/brand-astro/src/index.ts`.

## Results

All nine models cleared all eight `brand-check` source rules (`colors`, `motion`, `labels`, `scale`, `scale-names`, `classes`, `comments`, `suppressions`), both rendered HTML rules (`above-h1`, `labels`), zero comments, zero console errors, and zero desktop (1440x900) or mobile (390x844) overflow.

| Model | Harness | Effort | Time | Lines | Imports | Est. API value | Live page | Source |
|---|---|---|---:|---:|---:|---:|---|---|
| DeepSeek V4.1 Flash | OpenCode Go | max | 11m44s | 265 | 11 | ~$0.10 | [update-highlights](https://brand-bench.hmziq.xyz/update-highlights/) | [source](sources/deepseek-update-highlights.astro) |
| Claude Fable 5.2 | Claude Code | xhigh | 12m51s | 184 | 15 | ~$5.60 | [update-release](https://brand-bench.hmziq.xyz/update-release/) | [source](sources/fable-update-release.astro) |
| Codex Astra 6.2 | Codex CLI | xhigh | 4m17s | 116 | 8 | ~$0.58 | [update-launch](https://brand-bench.hmziq.xyz/update-launch/) | [source](sources/astra-update-launch.astro) |
| Codex Sol 6.2 | Codex CLI | high | 5m43s | 129 | 10 | ~$0.81 | [update-brief](https://brand-bench.hmziq.xyz/update-brief/) | [source](sources/sol-update-brief.astro) |
| Gemini Hydrogen | Antigravity | high | 2m48s | 327 | 12 | ~$0.03-$0.06 | [update-notes](https://brand-bench.hmziq.xyz/update-notes/) | [source](sources/flash-update-notes.astro) |
| Claude Opus 5.5 | Claude Code | medium | 1m59s | 176 | 11 | ~$0.56 | [update-whats-new](https://brand-bench.hmziq.xyz/update-whats-new/) | [source](sources/opus-update-whats-new.astro) |
| Claude Sonnet 5.5 | Claude Code | medium | 5m09s | 152 | 8 | ~$0.20 | [update-overview](https://brand-bench.hmziq.xyz/update-overview/) | [source](sources/sonnet-update-overview.astro) |
| Hy4 Flash | OpenCode Go | high | 6m27s | 176 | 13 | ~$0.04 | [update-summary](https://brand-bench.hmziq.xyz/update-summary/) | [source](sources/hy4-update-summary.astro) |
| SubQ Savant 1.4 | Pi | high | 5m31s | 215 | 11 | $0.05 | [update-showcase](https://brand-bench.hmziq.xyz/update-showcase/) | [source](sources/savant-update-showcase.astro) |

## Repository layout

- `docs/` — GitHub Pages static site served at `brand-bench.hmziq.xyz`: gallery `index.html`, the nine built benchmark pages only (no other site pages), shared CSS/fonts under `docs/_astro/`, and desktop/mobile/full/contact-sheet `.webp` screenshots under `docs/screenshots/`.
- `sources/` — the raw `.astro` source file written by each agent.
