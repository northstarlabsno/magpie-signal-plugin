# Magpie Signal for Claude

Magpie Signal records what competitor online stores do every day: prices and their history, sales, banners, discount codes, free-shipping offers, marketing emails, and Facebook and Instagram ads. This plugin connects Claude to it and adds three skills.

| Skill | Ask |
|---|---|
| `answer-competitor-sale` | "Ridge just started 30% off. Should we match it?" |
| `competitor-brief` | "What did my competitors do this week?" |
| `check-a-store` | "What is example.com running right now, and what apps does it use?" |

## Install

In Claude Code:

```
/plugin marketplace add https://magpiesignal.com/claude-plugin.json
/plugin install magpie-signal@magpie
```

Then run `/mcp`, choose `magpie` and sign in with your Magpie account. Accounts start at https://magpiesignal.com with a free trial.

In Claude, the same tools are in the Magpie Signal connector under Settings, Connectors.

## What it can't do

It is read-only. It returns records and writes drafts in the conversation; it can't change a store or a price, send an email or start an ad. Daily history covers the stores your account tracks, from the day each was added. The store-check tools work on any public store. Each tool call uses credits from your Magpie plan.

## Support

help@magpiesignal.com · https://magpiesignal.com/help · [Privacy](https://magpiesignal.com/privacy) · [Terms](https://magpiesignal.com/terms)
