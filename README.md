<p align="center">
  <img src="assets/logo.svg" alt="Argus" width="380">
</p>

<h3 align="center">A hundred eyes on your launch.</h3>

In Greek myth, Argus Panoptes was the watcher with a hundred eyes, and some of them were always awake. This Agent Skill gives your AI agent the same habit for launching a SaaS, app or indie product: look at the product, customers, competitors, communities and channels together, and keep one eye open for evidence that your plan is wrong.

Your product needs a distribution strategy, not another launch checklist. Argus picks three channels instead of fifteen, shows its sources, and says what it could not verify.

> Status: **v0.5.0**. Research is done by your agent with its own web tools, **and only when you give it a URL**. This repo has no crawler, no community-discovery API and no posting automation. The optional script only validates and renders JSON. 🇹🇷 [Türkçe README](README.tr.md)

## What you get

- Product and positioning audit
- Primary and secondary ideal customers
- Competitor and community research with an **evidence ledger** (source URL + access date)
- **Disconfirming evidence and kill criteria**, so the plan can be wrong in public
- Weighted channel ranking that never recommends promotion where it's banned
- 30-day sprint with weekly stop/go gates
- Draft positioning, three hooks, a launch post and a non-spammy reply
- Five measurable experiments, at least one startable within 48 hours

Two modes: **Quick** (one screen) and **Full** (everything above). Replies in your language.

## Install

```bash
git clone https://github.com/ardakaano/argus.git && cd argus
```

Then copy the inner `argus/` folder (the skill) to your agent's skills directory. The folder name must match the skill name (`argus`).

| Agent | Command |
|---|---|
| OpenCode | `mkdir -p ~/.config/opencode/skills && cp -R argus ~/.config/opencode/skills/` |
| Claude Code | `mkdir -p ~/.claude/skills && cp -R argus ~/.claude/skills/` |
| OpenAI Codex | `mkdir -p ~/.agents/skills && cp -R argus ~/.agents/skills/` |
| Hermes | `mkdir -p ~/.hermes/skills && cp -R argus ~/.hermes/skills/` |
| ChatGPT | `make zip`, then sidebar **Plugins > Skills > Create > Upload from your computer**; invoke with `@argus` (plan and workspace permitting) |
| Claude.ai | `make zip`, then **Customize > Skills > "+" > Create skill > Upload a skill**, and toggle it on (needs "Code execution and file creation" enabled) |

**Step-by-step for every platform** (install, check it loaded, first prompt, update, remove, troubleshooting, and a 30-second test): [HOWTO.md](HOWTO.md) · [Türkçe](HOWTO.tr.md). Project-scoped locations are in [`argus/references/platforms.md`](argus/references/platforms.md).

## Use

```text
/argus Analyze https://example.com for a US/UK market and a $300 launch budget.
/argus I have a micro-SaaS onboarding analytics tool. Help me find my first 20 users.
/argus Compare our positioning against credible competitors; show sources and dates.
/argus Web yok: B2B takvim uygulaması için hipotez odaklı bir lansman planı hazırla.
```

**Argus never researches unless you give it a URL.** No URL, no search, no fetch, even if your agent has web tools: you get a clearly labeled **hypothesis-only** plan and an offer to research once you send the link. The report renderer enforces this too: a live report without the URL you gave is rejected.

### Optional: research with tReg

`/argus Audit https://example.com for the US market. Use tReg for public research.`

Normal web research remains the default. Opt in per run to use tReg through an existing MCP connection or CLI. Argus does not install tReg or incur research charges without approval. If tReg is unavailable, Argus continues with ordinary web research if possible. See the [tReg integration notes](argus/references/treg.md).

## Optional report renderer (markdown or a shareable HTML page)

Python 3.10+, no dependencies. Your agent saves its findings as JSON, and the script validates and renders them:

```bash
python3 argus/scripts/render_report.py --template > findings.json       # skeleton
python3 argus/scripts/render_report.py findings.json -o plan.md          # markdown
python3 argus/scripts/render_report.py findings.json -o plan.html        # one-file HTML report
python3 argus/scripts/render_report.py findings.json --lang tr           # Turkish headings
python3 argus/scripts/render_report.py findings.json --check --strict    # quality gate only
```

It rejects malformed findings (for example, a "verified" claim without a URL and date), warns about quality-gate gaps, and neutralizes pipes, newlines and raw HTML in text that came from the web. See [`report-format.md`](argus/references/report-format.md).

The HTML report is a single self-contained file: inline CSS, no scripts, no external requests, dark/light theme, print-ready. Send it to a teammate or print it to PDF.

Samples (the product is fictional): [`example-report.html`](argus/examples/example-report.html), [`example-report.md`](argus/examples/example-report.md), and Turkish [`example-report.tr.html`](argus/examples/example-report.tr.html) / [`.tr.md`](argus/examples/example-report.tr.md).

## Does it work? Evals

Skills should be tested, not just written. [`evals/`](evals/README.md) has eight behavioural scenarios (live URL audit, no-web hypothesis mode, a prompt-injection page, a Turkish request about a forum that bans promotion, no URL with web tools available, a Quick answer with a URL, a pasted page, a language the renderer has no headings for). The first five were run with and without the skill, the last three with the skill only. Results and what they changed are in [`evals/RESULTS.md`](evals/RESULTS.md).

## Layout

```text
argus/                        ← repo
├── argus/                    ← the skill (copy this folder)
│   ├── SKILL.md
│   ├── references/           research, scoring, experiments, copywriting, report-format, platforms
│   ├── assets/report-template.md
│   ├── scripts/render_report.py
│   └── examples/             input/output JSON (en, tr) and rendered reports
├── assets/                   logo, icon, social preview, build_logo.py
├── evals/                    scenarios, injection fixture, graded results
├── tests/test_render.py
├── Makefile                  test | examples | logo | zip
└── .github/workflows/test.yml
```

## Use it on a website

[`site/argus.json`](site/argus.json) holds everything about the skill in one file (texts in English and Turkish, install steps for six platforms, the full skill files with SHA-256, a ready system prompt). [`site/argus.lite.json`](site/argus.lite.json) is the same without file contents, enough to render pages. Both are generated: `make site`, and a test fails if they go stale.

## Develop

```bash
make test       # 93 tests, stdlib only
make examples   # regenerate rendered examples (a test checks they are in sync)
```

## Roadmap

- [x] Vendor-neutral Agent Skills instructions
- [x] Evidence, safety and disconfirmation protocol
- [x] Validating, localized renderer with lint and CI
- [ ] Real-world evaluation on several products and languages
- [ ] Optional approved source adapters with caching and rate limits
- [ ] Opt-in recurring market signals (user approval required)

## Contributing

PRs welcome: scoring calibration, source verification, translations, install testing on more agents. Please don't contribute scraping that bypasses access controls, unsolicited mass messaging, or invented data.

## Author

Created by [Arda Kaan Özcan](https://github.com/ardakaano).

## License

MIT. See [LICENSE](LICENSE). The logo in `assets/` is © Arda Kaan Özcan, under the same license.
