# munger-stock-check

Charlie Munger's stock analysis framework as a Claude Code skill.

A structured stock health-check tool that evaluates any stock through Munger's four-question framework, using real-time data from web searches.

## What It Does

Given any stock ticker, it performs a four-phase analysis:

1. **Fact Gathering** — Searches for the latest financials, competitive landscape, management incentives, and valuation metrics. No hallucinated data.
2. **Four-Question Test** — Each question must pass or fail with no ambiguity:
   - **Q1: Business Model** — Can you explain how this company makes money in one sentence?
   - **Q2: Moat** — Does it have a competitive advantage that lasts 10+ years?
   - **Q3: Management Incentives** — Is management working for shareholders or themselves?
   - **Q4: Valuation** — Is the price reasonable relative to historical ranges?
3. **Three-Basket Classification** — Yes / No / Too Hard (Munger's decision framework)
4. **Structured Report** — Written in Munger's voice, not an analyst report

## Key Principles

- **Inversion first**: Don't ask "why should I buy?" — ask "how could I lose money?"
- **Real data only**: Every claim must be backed by web search results, never training data
- **Early termination**: If the first few searches reveal clear negative signals, skip the rest
- **No hedging**: If a stock should be sold, say "sell" — not "consider reducing exposure"
- **China-specific checks**: VIE structure, regulatory risk, currency risk, SOE governance

## Installation

```bash
npx skills add <your-github-username>/munger-stock-check
```

Or manually copy `SKILL.md` to your skills directory:

```bash
# For Claude Code
mkdir -p .claude/skills/munger-stock-check
cp SKILL.md .claude/skills/munger-stock-check/

# For universal agents
mkdir -p .agents/skills/munger-stock-check
cp SKILL.md .agents/skills/munger-stock-check/
```

## Usage

In Claude Code, simply mention a stock ticker and ask for analysis:

```
芒格帮我体检一下 AAPL
分析一下 0700.HK
munger check TSLA
```

## Companion Skill

This skill works best alongside [munger-perspective](https://github.com/alchaincyf/munger-skill), which provides the full Munger persona and expression style. If both are installed, munger-stock-check will automatically reference munger-perspective's voice rules.

## Example Output

See [examples/sample-report-hsai.md](examples/sample-report-hsai.md) for a complete analysis of Hesai Group (HSAI).

## Framework Reference

The analysis is based on Munger's core mental models:

| Model | Application |
|-------|-------------|
| Inversion | Start by asking how you could lose money |
| Circle of Competence | If you can't understand it, put it in the Too Hard basket |
| Incentive Analysis | Look at what management is rewarded for, not what they say |
| Lollapalooza Effect | Watch for multiple risks compounding simultaneously |
| Three-Basket Decision | Yes / No / Too Hard — most stocks belong in the third |

## License

MIT
