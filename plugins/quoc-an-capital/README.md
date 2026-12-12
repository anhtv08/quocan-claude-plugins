# Quoc An Capital

Value-investing research skills from Quoc An Capital, backed by trusted data from the Quoc An Capital MCP connector (fundamentals, valuation history, SEC filings, earnings transcripts, insider activity, 13F super-investors, and Quoc An's model portfolio and research posts).

## Requirements
- An active Quoc An Capital subscription — https://data.quocancapital.com
- The Quoc An Capital connector (`https://data.quocancapital.com/connector/mcp`), included in this plugin. Sign in when Claude prompts you.

## Install
In Claude Code:
```
/plugin marketplace add anhtv08/quocan-claude-plugins
/plugin install quoc-an-capital@quoc-an-capital
```
Or install **Quoc An Capital** from the Claude plugin directory. The first time a skill calls the connector, sign in with your Quoc An Capital account.

## Skills
| Skill | What it does |
|---|---|
| `/us-value-framework` | Full value framework on a US-listed stock: scope gates, 10-year quality scorecard, management and alignment tests, bear/base/bull intrinsic value vs a 15% hurdle, variant view, pre-mortem and a sourced research memo. Also does holding reviews, quality screens and market-temperature checks. |

Examples: "/us-value-framework MSFT", "Is V a buy at today's price?", "Review my holding in GOOGL", "Screen for quality compounders under 20x FCF".

## Roadmap
More skills will be added over time (super-investor tracking, holding reviews, sector frameworks, other markets).

## Changelog
- **1.0.0** — First public release: `/us-value-framework`.

## Disclaimer
For research and education only. Not personalised investment advice or a recommendation to buy or sell any security.
