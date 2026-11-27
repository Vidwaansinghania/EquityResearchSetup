# EquityResearchSetup

A starter kit for a one-person equity research desk: an Obsidian vault with Claude Code working inside it, free market data from Alpha Vantage, SEC EDGAR and Yahoo Finance, reports styled in each company's own brand colours, and a writing skill that keeps the output from reading as machine-written.

[Overview](#overview) · [What's inside](#whats-inside) · [Quick start](#quick-start) · [How a company gets covered](#how-a-company-gets-covered) · [Related repos](#related-repos) · [License](#license)

If this saves you time, please star the repo. It tells me the kit is worth keeping up to date.

## Overview

The kit is cut down from a larger personal setup that runs school, job applications and a portfolio from one vault. Everything that isn't equity research has been left out. What is left:

| Part | What it does |
|---|---|
| Vault template | Rules files Claude reads at the start of each session, a data-source note, and a blank company folder with ten numbered report notes |
| Data | Alpha Vantage through its official MCP server (free key, 25 calls a day), plus local MCP servers for SEC EDGAR and Yahoo Finance that need no key |
| Branding | A `company-brand` skill that finds each company's palette from its design tokens, brand book or logo, and a contrast script that decides which colours can carry text |
| Voice | A hook that makes Claude apply the [human-voice skill](https://github.com/Vidwaansinghania/I-Hate-AI-Writing) on every message |
| Method | Single analyst, one folder per company: DCF and comps, bull/base/bear with probabilities, a football field, and three ratings only (BUY, HOLD, SELL) |

[SETUP.md](SETUP.md) is the full guide: install steps, the reasoning behind each rule, Alpha Vantage setup, the branding method with worked examples, and a checklist. Read it once before you start.

## What's inside

```
vault-template/
├── CLAUDE.md                          root rules: who you are, research standards, stay-in-the-vault rule
├── _Changelog.md
├── Coverage.base                      live table of every call, read from each company's _Index
├── mcp.example.json                   edgar and yfinance servers; rename to .mcp.json
├── claude/                            rename to .claude after you download
│   ├── settings.json                  the human-voice hook
│   ├── memory/MEMORY.md               empty memory index
│   └── skills/company-brand/          SKILL.md and contrast_check.py
├── Research Toolkit/
│   ├── CLAUDE.md · _Index.md · _Changelog.md
│   └── Data sources.md                which source for which job, Alpha Vantage call rules, EDGAR access
└── Coverage/
    ├── CLAUDE.md · _Index.md · _Changelog.md    the research workflow
    └── _Template/                     blank company node: _Index, 00–09, _Working Notes
```

The human-voice skill itself is not copied here. Install it from [I-Hate-AI-Writing](https://github.com/Vidwaansinghania/I-Hate-AI-Writing) so you get its updates.

## Quick start

1. Install [Obsidian](https://obsidian.md), Claude Code (the Claude desktop app's Code tab is simplest), Python 3.11 or newer, and [uv](https://docs.astral.sh/uv/).
2. Create two new, empty folders side by side: `ResearchVault` and `ResearchTools`. Claude Code can read, write and run commands in whatever folder it is opened in, so give it a folder of its own and never open it in your home folder or a drive root.
3. Download this repo (Code → Download ZIP) and copy everything inside `vault-template/` into `ResearchVault`. Then rename two things: the `claude` folder to `.claude`, and `mcp.example.json` to `.mcp.json`. Claude Code only looks for those names, with the leading dot. They ship without it so they upload and download cleanly. On Windows, File Explorer hides dot-names until you turn on View → Show → Hidden items.
4. Install the human-voice skill: save [SKILL.md from I-Hate-AI-Writing](https://github.com/Vidwaansinghania/I-Hate-AI-Writing) as `ResearchVault/.claude/skills/human-voice/SKILL.md`.
5. Edit `.mcp.json`: put your name and email in `EDGAR_IDENTITY`. SEC EDGAR refuses requests without them.
6. Get a free Alpha Vantage key at [alphavantage.co](https://www.alphavantage.co/support/#api-key) and add the connector: in the Claude desktop app under Settings → Connectors, or on the command line with `claude mcp add --transport http alphavantage https://mcp.alphavantage.co/mcp`. You paste the key into Alpha Vantage's own page, so it never sits in a file.
7. Open `ResearchVault` as a vault in Obsidian, and open Claude Code in the same folder. Attach [SETUP.md](SETUP.md) and paste the prompt from its "Start here" section. Claude asks you the `[ASK]` questions in `CLAUDE.md` and fills them in.
8. Start a new session so the hook loads, and ask Claude to quote the reminder it received with your message. If it can, the hook works.

On macOS or Linux, change `"shell": "powershell"` to `"bash"` in `.claude/settings.json` and `Write-Output` to `echo`.

## How a company gets covered

Ask Claude: "Start a new coverage node for `<TICKER>`. Follow Coverage/CLAUDE.md. Gather the working notes first and stop for me to review them before drafting."

| Step | What happens | Where it lands |
|---|---|---|
| Gather | Filings from EDGAR, consensus and peers from stockanalysis.com, earnings history and transcripts from Alpha Vantage, rates from FRED | `_Working Notes.md`, `data/` |
| Brand | The company-brand skill sources the palette and checks contrast | Brand palette table in `_Working Notes.md` |
| Draft | Notes 01 to 09, every number tied to the working notes | `01`–`09` |
| Value | DCF primary, comps secondary, three scenarios with probabilities, football field | `05 - Valuation`, `08` |
| Call | The probability-weighted return mapped onto your bands | `_Index` front matter, which feeds `Coverage.base` |
| Export | PDF, DOCX and an Excel model in the company's colours | The company folder |

Read `_Working Notes.md` before Claude drafts, and check three numbers against the 10-K yourself. When one is wrong, fix the rule in `Data sources.md`, not only the number.

## Related repos

Please star the ones you use.

| Repo | What it adds |
|---|---|
| [I-Hate-AI-Writing](https://github.com/Vidwaansinghania/I-Hate-AI-Writing) | The human-voice writing skill the hook points at |
| [Multi-Agent-Equity-Research](https://github.com/Vidwaansinghania/Multi-Agent-Equity-Research) | Ten agents in eight stages: analysts, a valuation agent, bull and bear, a judge, a risk gate and a writer, ending in a branded report, a model workbook and a logged call. Try it once you have covered a few companies by hand, and compare the calls |
| [Finance-Skills](https://github.com/Vidwaansinghania/Finance-Skills) | Four investment-committee roles as prompt-only skills, for a second opinion on a call |
| [Vault-Health-Check](https://github.com/Vidwaansinghania/Vault-Health-Check) | Finds broken links and orphan notes after you move folders |
| [Self-Improver-Loop](https://github.com/Vidwaansinghania/Self-Improver-Loop) | Reviews your recent sessions and reports what Claude keeps getting wrong |

## License

Apache 2.0. See [LICENSE](LICENSE). Research produced with this kit is educational and not investment advice.
