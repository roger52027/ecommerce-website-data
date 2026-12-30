# Ecommerce Website Data — Ecommerce Store Search & Analytics

> Search 10M+ ecommerce stores and ecommerce websites. Get ecommerce data, Shopify store analytics, revenue trends, tech stack, and decision-maker contacts — all for free.

Powered by [EcCompass AI](https://eccompass.ai) — one of the world's largest DTC databases — this skill delivers *free, live data* on 10M+ ecommerce stores with 100+ analytics fields.

This is the generic build. It is a `SKILL.md` plus `scripts/query.py`, so any agent that can read a GitHub repository can install it. Platform-specific builds (OpenClaw, Claude Code, Codex, Hermes, WorkBuddy) live in their own repositories.

## What You Can Do

Search Stores — "Find Shopify stores selling pet food with 10k+ Instagram followers"

Domain Analytics — "Show me ooni.com's GMV trend and tech stack"

Lead Contacts — "Get decision-maker emails for this brand"

## Setup

**100% Free. One-minute setup.**

### 1. Install the skill

```bash
git clone https://github.com/roger52027/ecommerce-website-data.git
cd ecommerce-website-data
```

Or paste this to your agent:

> Install this skill: https://github.com/roger52027/ecommerce-website-data
> My APEX_TOKEN is: your_token_here

Repository: https://github.com/roger52027/ecommerce-website-data

### 2. Configure the token

```bash
export APEX_TOKEN="your_token_here"
```

Add that line to `~/.zshrc` or `~/.bashrc` to make it persistent. Desktop agents that do not inherit shell variables can save the token once:

```bash
python3 scripts/query.py configure your_token_here
```

The `APEX_TOKEN` environment variable takes precedence. Get your free token at [eccompass.ai](https://eccompass.ai) → Dashboard → API Access → Create Token.

## Quick Start

Run from the skill directory (paths are relative to the skill root):

```bash
# Search by keyword
python3 scripts/query.py search "pet food"

# Search with country + platform filters
python3 scripts/query.py search "coffee" --country CN --platform shopify

# Filter only (no keyword)
python3 scripts/query.py search --country US --platform shopify --min-gmv 1000000

# Get full analytics for a domain
python3 scripts/query.py domain ooni.com

# Historical GMV and traffic trends
python3 scripts/query.py historical ooni.com

# Installed apps/plugins on a store
python3 scripts/query.py apps ooni.com

# App marketplace analytics
python3 scripts/query.py app-list --keyword klaviyo
python3 scripts/query.py app-detail 1.klaviyo-email-marketing

# LinkedIn contacts
python3 scripts/query.py contacts ooni.com

# Credit balance (free)
python3 scripts/query.py usage
```

## Credits

Calls spend AI credits from your plan's monthly balance (shared by all your tokens): `search` and `app-list` cost 1 credit + 1 per 10 records returned; `domain`, `historical`, `apps`, `contacts`, `app-categories`, `app-detail` and `app-history` cost 1 credit each; `usage` is free. The same command for the same domain or app is charged once per 24 hours, and empty or failed results are refunded. `apps <domain>` is plugins installed on a store. Run `python3 scripts/query.py usage` to check your balance.

## Data Coverage

Powered by ECcompass.ai — one of the world's largest DTC databases — this skill delivers free, monthly-updated live data on 10M+ global ecommerce stores.

| Metric | Value |
|--------|-------|
| Total domains | 10,000,000+ |
| Countries | 200+ |
| Platforms | Shopify, WooCommerce, Wix, Squarespace, BigCommerce and more |
| GMV data | 2023–2026 yearly + last 12 months |
| Social media | Instagram, TikTok, Twitter/X, YouTube, Facebook, Pinterest |
| Update frequency | Monthly |

## Requirements

- Python 3.6+
- Network access to `api.eccompass.ai`
- `APEX_TOKEN` environment variable (get yours at [eccompass.ai](https://eccompass.ai))

## API Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/public/api/v1/search` | POST | Search domains with keyword, filters, ranges, and sorting |
| `/public/api/v1/domain/{domain}` | GET | Full analytics for a single domain |
| `/public/api/v1/historical/{domain}` | GET | Monthly GMV and traffic history (2023+) |
| `/public/api/v1/installed-apps/{domain}` | GET | Installed apps/plugins with vendor details |
| `/public/api/v1/apps/categories` | GET | App marketplace categories |
| `/public/api/v1/apps` | GET | List or search apps by category or keyword |
| `/public/api/v1/apps/{appId}` | GET | App detail |
| `/public/api/v1/apps/{appId}/install-history` | GET | Monthly install history for one app |
| `/public/api/v1/contacts/{domain}` | GET | LinkedIn contacts (name, position, email) |
| `/public/api/v1/usage` | GET | Credit balance, plan limits and prices (free) |

## Documentation

- [AI Instructions](SKILL.md) — How the agent uses this skill
- [API Schema](references/schema.md) — Full response format and field definitions
- [Usage Examples](references/examples.md) — Real-world scenarios with sample output

## License

Proprietary — [EcCompass AI](https://eccompass.ai)

## Support

For questions, issues, or feature requests, visit [EcCompass AI](https://eccompass.ai).
